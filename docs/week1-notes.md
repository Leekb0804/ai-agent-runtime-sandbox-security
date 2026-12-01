# v0.1 1주차 메모: 알려진 한계

1주차 관측 배관(execve → ring buffer → 로더 → JSON)의 알려진 한계.
"시점"은 해결 예정 시점이다. 해결하면 체크하고, "해결" 줄에 해결 커밋의 제목을 적는다.

## 해결할 것

### 로그 무결성

- [x] **loader.c가 filename을 JSON 이스케이프하지 않음**
  - 이유: 따옴표·개행이 든 파일 이름을 exec하면 가짜 JSON 줄을 끼워 넣어 로그를 위조할 수 있다.
  - 시점: w1d3
  - 해결: "w1d3: 탐지기 디스패처와 더미 탐지기, JSON 이스케이프 추가"
- [ ] **드롭 수가 로더 종료 때 한 번, 전체 합계로만 출력됨** (`loader.c`, `run_scenarios.sh`)
  - 이유: 실행 중에는 드롭을 볼 수 없고, 어느 세션(시나리오)의 이벤트가 버려졌는지 나뉘지 않는다. 로더가 SIGKILL 이나 크래시로 끝나면 출력되지 않고, 맵을 pin 하지 않아 나중에 읽을 수도 없다. 러너는 드롭이 있으면 실행 전체를 실패로 보지만 어느 시나리오인지는 알려 주지 못한다.
  - 시점: w5
  - 해결: (미해결)

### 관측 범위

- [ ] **execveat은 관측하지 않음**
  - 이유: sys_enter_execve만 붙어 있어 execveat(fexecve 포함)으로 실행하면 이벤트가 남지 않는다.
  - 비고: w4 의 EVT_EXEC_PATH(security_bprm_check)는 execveat 실행도 본다. 요청 이름 /dev/fd/3, 최종 이름 memfd:x 로 기록되고 exec_identity [M] 이 울렸다 [VM확인, 한 번, s07]. EXEC 이벤트(sys_enter_execve)는 여전히 남지 않는다.
  - 시점: w4
  - 해결: (미해결)
- [ ] **세션마다 부트스트랩 EXEC(/proc/self/exe)가 먼저 기록됨**
  - 이유: mycontainer_run이 phase2 진입을 위해 스스로를 re-exec하는 것이므로, 탐지기가 이를 에이전트 행동으로 오인하지 않게 걸러야 한다.
  - 비고: w2d3 결정으로 v0.2 이후로 미룬다. write_exec_boundary 는 TAG_HIT 만 보므로 영향이 작고, 더미 탐지기만 이 EXEC 를 SUSPECT 로 판정한다. w4: EXEC_PATH 에서는 (mycontainer_run, src, Agent-Runtime-Security-Project, 호스트 경로)로 보이며, 임시 위치가 아니라서 exec_identity 는 판정하지 않는다 (정상 시나리오 판정 0개 [VM확인]. 이 줄 자체를 따로 시험하지는 않았다).
  - 시점: v0.2 이후 (w2d3 결정으로 미룸)
  - 해결: (미해결)
- [ ] **sh -c 의 마지막 명령으로 실행한 /tmp/trigger 의 execve 이벤트가 컨테이너 안에서 관측되지 않음**
  - 이유: '; true' 를 붙이면 관측됨 (s99 시나리오로 재현). 4일차부터 s99 명령에 '; true' 가 붙어 있어서 이 현상이 가려져 있었다.
  - 비고: 호스트 busybox strace 로는 두 경우 모두 execve 가 호출되어 BPF 프로그램 또는 로더 쪽을 의심한다. 원인 미상. s00 의 실제 로그(tools/fixtures/real_s00_benign)에서는 /bin/ls 가 /bin/sh 와 같은 pid 로 제자리 실행되었는데도 정상 관측되었으므로 제자리 exec 자체가 원인은 아니며, 실행 대상이 직접 만든 #!/bin/sh 스크립트라는 점이 차이일 수 있다 (미확인). 2주차 월요일에 로더를 직접 띄워 두 스크립트를 비교하면서 조사한다. w2d1 조사: 로더를 직접 띄운 수동 실행(4회)과 러너 경유 실행(34회)에서 '; true' 없는 제자리 exec 가 모두 관측되어 재현되지 않았다. #!/bin/sh 스크립트라는 점도 차이가 아니었다. 38회 중 누락 0회이며 원인은 규명하지 못했다. 로더는 10/3 빌드, run_container.sh 는 10/4 수정본 기준(VM 시각)이고 FAIL 당시와 같은 빌드였는지는 확인하지 못했다.
  - 시점: w2
  - 해결: (미해결. w2d1 재현 불가, 원인 미규명)
- [ ] **EXEC_PATH 는 dentry 이름을 세 단계(최종, 부모, 조부모)만 읽어 위치를 정확히 가리지 못함** (`exec_path.h`, `exec_identity.c`)
  - 이유: bpf_d_path 를 이 훅에서 쓸 수 없어 이름만 읽는다. /tmp/sub/x 는 (x, sub, tmp)라서 "/tmp 안" 으로 못 가리고, <d>/var/tmp/x 는 /var/tmp/x 와 구분되지 않는다. 별도 마운트(/dev/shm)는 부모가 / 로 보여 구분되지 않을 것이다 [추론].
  - 시점: v0.2 이후
  - 해결: (미해결)
- [ ] **security_bprm_check 에 fentry 프로그램 두 개가 붙어 exec 마다 두 번 호출되고, 미스 경로 비용은 측정하지 않음** (`tag_hit.h`, `exec_path.h`)
  - 이유: on_bprm_check(태그로 거름, 세션 밖 exec 도 봄)와 on_exec_path(세션 cgroup 으로 거름)가 같은 함수에 따로 붙어 있어, 호스트의 모든 exec 가 두 프로그램을 차례로 지난다. 거의 모든 호출은 맵 조회 한 번 뒤 바로 끝나는 미스 경로지만, 감시를 켰을 때 호스트 exec 가 얼마나 느려지는지는 재지 않았다 (설계 메모 2주차 5절 3번의 "미스 경로 성능").
  - 비고: 하나로 합쳐도 두 조건(태그, 세션 cgroup)을 따로 조회해야 하므로 아끼는 것은 프로그램 진입 한 번이다 [추론]. 분리한 이유는 문서에 없고, w4d1 커밋이 기존 TAG_HIT 출력을 바꾸지 않도록 시험으로 고정한 것으로 보아 기존 프로그램을 건드리지 않으려 한 것으로 본다 [추론].
  - 시점: 미정
  - 해결: (미해결)
- [ ] **판정에 쓰지 않는 EXEC 가 EXEC_PATH 와 함께 나와 링버퍼와 로그를 나눠 씀** (`watcher.bpf.c`, `exec_path.h`)
  - 이유: 세션 안 exec 하나가 EXEC(288 B)와 EXEC_PATH(480 B)를 둘 다 내고, 헤더와 요청 이름(256 B)이 겹친다. 운영 탐지기는 EXEC 를 구독하지 않는다(write_exec_boundary 는 TAG_HIT, exec_identity 는 EXEC_PATH). EXEC 를 쓰는 것은 더미 탐지기, expect.json 의 양성 검사, 리포트뿐이다. 256 KB 링버퍼는 종류를 가리지 않고 공유하므로, 몰아치는 exec 에서 EXEC 가 판정용 이벤트(EXEC_PATH, TAG_HIT)의 자리를 차지할 수 있다. 레코드 헤더를 더해 exec 당 약 784 B, 로더가 비우기 전 약 330번(EXEC 가 없으면 약 530번)으로 계산된다 [추론, 구조체 크기로 계산, 측정 안 함].
  - 비고: 두 이벤트를 잇는 키가 없어 pid 와 시각 순서로만 짝지을 수 있고, 개수도 1:1 이 아니다(셔뱅 스크립트 1:2, execveat 0:1, 실패한 execve 1:0 [추론]). 그래서 로그에서 실행 횟수를 세면 종류에 따라 값이 다르다. EXEC 만 주는 정보(실패한 실행 시도, 경로 해석 전 요청 이름)가 있고 expect.json·fixture·리포트 시험이 EXEC 에 묶여 있어 바로 없애지 않는다. 지금까지 회귀의 드롭은 0이다. 미스 경로 측정과 함께 부하 측정 뒤에 정한다.
  - 시점: 미정
  - 해결: (미해결)

### fail-closed

- [x] **로더가 꺼져도 pin된 map이 남아 있어 agent-run이 조용히 성공함**
  - 이유: map 등록은 성공하지만 프로그램이 detach돼 있어 관측 없이 세션이 실행된다.
  - 시점: w3 (3주차 초, 실제 kill 구현 전)
  - 해결: "w3d1: 로더 생존을 flock 잠금으로 확인하고 없으면 세션을 시작하지 않음"
- [x] **bpf_obj_get 실패 시 아무 출력 없이 진행함** (`mycontainer_run.c`)
  - 이유: 로더를 한 번도 띄우지 않아 map이 없을 때도 감시 없이 컨테이너가 실행되고, 사용자는 이를 알 수 없다.
  - 시점: w3 (3주차 초, 실제 kill 구현 전)
  - 해결: "w3d1: 감시 맵을 못 열거나 등록하지 못하면 세션을 시작하지 않음"
- [x] **ring buffer 드롭 카운터 없음**
  - 이유: 버퍼가 가득 차면 `bpf_ringbuf_reserve` 실패로 이벤트가 버려지는데, 몇 개가 버려졌는지 남지 않아 로그 누락을 감지할 수 없다.
  - 시점: w3 (3주차 초, 실제 kill 구현 전)
  - 해결: "w3d2: 러너가 로더의 ring buffer 드롭 수를 읽어 0 이 아니면 인프라 검증 실패"
- [ ] **탐지기가 연속 오류 5회를 내면 영구히 꺼지고, 알림은 stderr 한 줄뿐** (`dispatcher.c`)
  - 이유: 꺼진 탐지기를 다시 켜는 경로가 없어, 이후 세션 내내 그 탐지기의 판정이 나오지 않는다.
  - 비고: 공격자가 오류를 유발해 탐지기를 끌 수 있음(fail-open), kill switch 연결 시 fail-closed 정책과 함께 결정
  - 시점: w3
  - 해결: (미해결)
- [x] **탐지기가 16개(MAX_DETECTORS)를 넘으면 경고만 남기고 등록하지 않음** (`dispatcher.c`)
  - 이유: 등록에 실패한 탐지기가 빠진 채로 로더가 정상 시작해, 감시가 빠졌다는 사실을 알기 어렵다.
  - 비고: 등록은 main 이전이라 실패 플래그를 세우고 main에서 시작을 거부하는 방식 검토. w2d3 결정으로 v0.2 이후로 미룬다. 지금 탐지기는 몇 개뿐이라 급하지 않고 탐지기가 늘 때 다시 본다.
  - 시점: v0.2 이후 (w2d3 결정으로 미룸)
  - 해결: "w3d2: 탐지기 개수가 상한을 넘으면 등록을 거부하고 시작하지 않음"
- [x] **등록된 탐지기 목록을 시작 시 출력하지 않고, 같은 이름도 중복 등록됨** (`dispatcher.c`)
  - 이유: 어떤 탐지기가 켜졌는지 확인할 수 없고, 같은 탐지기가 두 번 판정을 낼 수 있다.
  - 비고: w1d3 의 탐지기 중복 판정 사건이 계기.
  - 시점: w3 (3주차 초, 실제 kill 구현 전)
  - 해결: "w3d2: 탐지기 이름이 비었거나 중복이면 등록을 거부하고 시작 시 목록을 출력"

### 탐지기 연동

- [ ] **ts_ns(부팅 후 경과 ns)와 meta.json의 벽시계 시각을 맞추려면 변환 필요**
  - 이유: `bpf_ktime_get_ns()`는 CLOCK_MONOTONIC 기준이라, 세션 시작/종료 시각과 바로 비교할 수 없다.
  - 시점: w5
  - 해결: (미해결)
- [x] **더미 탐지기(dummy_block, dummy_suspect)가 운영 로더에서 같이 돎**
  - 이유: dummy_suspect 는 모든 EXEC 를 SUSPECT 로 판정해 오탐 측정에 노이즈가 되고, dummy_block 은 /tmp/trigger 를 exec 하면 실제 kill 을 일으킨다.
  - 비고: 로더에 탐지기 선택 옵션을 둔다 (기본은 write_exec_boundary 만, 더미는 러너가 켠다). 관찰 모드(--no-kill) 결정과 같은 로더 옵션 설계이므로 함께 정한다. argv[1](세션 루트) 호환 유지.
  - 시점: w3
  - 해결: "w3d2: 로더에 --detectors 옵션을 추가하고 러너가 필요한 탐지기를 명시해 켠다"
  - 확인: 기본 로더는 write_exec_boundary 만 켜고 더미는 --detectors 로 명시해야 켜진다. 러너는 더미를 명시해 켜고 시나리오 5/5 통과
- [ ] **삭제된 파일의 태그가 write_tags 에 남아, inode 번호가 재사용되면 무관한 파일의 실행에 TAG_HIT 가 날 수 있음** (`write_tag.h`, `tag_hit.h`)
  - 이유: write_tags 칸을 지우는 코드가 없다 [코드확인]. 파일 삭제(unlink)를 보는 훅이 없어서, 칸은 LRU 축출이나 로더 종료(맵 소멸) 때만 사라진다. 키가 (dev, ino)이므로 파일시스템이 삭제된 파일의 inode 번호를 새 파일에 다시 주면, 그 파일의 실행이 옛 세션이 쓴 파일의 실행으로 보인다. 세션 밖에서 실행하면 write_exec_boundary 가 BLOCK 을 낸다 (오탐) [추론, 재현 안 함].
  - 비고: pin 하지 않아도 로더가 떠 있는 동안에는 같은 위험이 있다. pin 하지 않기로 한 w5d4 결정(수용한 한계 "쓰기 태깅은 …" 항목의 비고 (2))은 위험이 남는 기간을 로더 한 번의 수명으로 줄일 뿐 없애지 않는다. 같은 파일시스템에서 번호가 겹쳐야 하므로 드물 것으로 본다 [추론]. 비슷한 항목으로 "cgroup id가 재사용되는지 확인하지 않음"이 있다.
  - 시점: 미정
  - 해결: (미해결)
- [ ] **write_tags 가 끝난 세션의 태그로 상한(10240) 근처까지 차서, 살아 있는 세션의 새 태그가 LRU 로 밀려날 수 있음 (미탐)** (`write_tag.h`)
  - 이유: 회귀 150세션을 돌린 뒤 write_tags 크기가 10066(w5d3), 9927(w5d5 재실행)이었다 [VM확인, 두 번: 누수 점검의 INFO write_tags 줄]. 칸을 지우는 코드가 없어(바로 위 항목) 끝난 세션과 지워진 파일의 태그가 남는다. 맵이 차면 LRU 축출이 일어나고, 밀려난 칸이 방금 쓴 파일의 태그면 그 파일의 실행에 TAG_HIT 가 나지 않는다 [추론].
  - 비고: 실제로 밀려나 놓친 사례는 보지 못했다. 파일 15000개를 더 써도 처음 쓴 payload 태그가 살아 있었던 시험이 있다 (수용한 한계 "mmap 쓰기 뒤 실행과 LRU 축출 뒤 실행의 미탐 여부를 확인하지 못함" 항목). 이 항목은 그 시험과 달리, 평소 사용에서도 맵이 상한 근처에 머문다는 관찰을 근거로 한다. 삭제 경로(파일 삭제 훅, 세션 종료 때 정리, 오래된 칸 정리)는 write_tags pin 재검토, "세션 도중 로더가 죽어도 …" 항목과 함께 정한다.
  - 시점: w5d5
  - 해결: (미해결)

### 세션 대응과 kill switch

- [x] **kill 구현에 세션의 cgroup 경로가 필요한데 지금은 id만 있음**
  - 이유: cgroup 경로가 있어야 cgroup.kill 등으로 세션을 종료할 수 있다.
  - 비고: 새 필드 없이 세션 ID 끝 숫자로 `/sys/fs/cgroup/mycontainer-<숫자>` 를 만들고, 디렉토리를 fd 로 열어 inode 가 cgroup_id 와 같을 때만 `cgroup.kill` 에 쓴다 (`kill_cgroup.c`).
  - 시점: w3
  - 해결: "w3d2: BLOCK 이면 세션 cgroup 을 cgroup.kill 로 종료하고 결과를 기록 (sent/already_gone/failed/skipped)"
- [x] **BLOCK이면 무조건 종료할지, 평가용 관찰 모드를 둘지 정하지 않음**
  - 이유: 오탐 평가 중에는 종료 없이 BLOCK 판정만 모아야 할 때가 있다.
  - 비고: 평가용으로만 쓰고 README 에 명시. 기본값이 되면 이 도구의 의미가 사라짐.
  - 시점: w3
  - 해결: "w3d2: 로더 관찰 모드(--no-kill) 추가, BLOCK 시 종료 대신 would_kill 기록"
  - 확인: 기본은 종료, --no-kill 이면 would_kill 만 기록. 단위 테스트(test_kill_session, test_verdict_handler)와 mock, VM 에서 실제 로더와 컨테이너로 수동 확인 (rc=0, would_kill 세션당 한 줄)
- [ ] **cgroup id가 재사용되는지 확인하지 않음** (`session_log.c`)
  - 이유: 재사용되면 캐시한 cgroup id → 세션 대응이 끝난 세션을 가리킬 수 있다.
  - 비고: 재사용 여부를 확인한 결과를 이 줄에 기록. 죽은 세션의 감시 맵 항목이 남던 경로(외부 kill, 시간 초과, Ctrl-C 에서 mycontainer_run 이 맵 항목을 지우기 전에 죽음. 러너로 재현함)는 정리 단계의 감시 맵 항목 삭제("w4d1: run_container.sh 정리 단계에서 감시 맵 항목 삭제 (외부 kill 경로)")와 TERM/INT 처리("w4d1: run_container.sh TERM/INT 처리 - 시간 초과·Ctrl-C 경로 정리")로 남지 않게 했다. cgroup id 재사용 여부 확인은 여전히 미완.
  - 시점: w3
  - 해결: (미해결)
- [ ] **세션 도중 로더가 죽어도 실행 중인 세션은 감시 없이 계속 돎**
  - 이유: 로더 생존은 agent-run 시작 시점에만 확인하므로(w3d1), 확인을 통과한 뒤 로더가 죽으면 이벤트 수집과 판정, kill이 멈춘 채 에이전트가 계속 실행되고 사용자는 알 수 없다.
  - 비고: 완화책은 관리자(mycontainer_run)가 세션 동안 주기적으로 myc_loader_alive 를 확인하고 로더가 없으면 스스로 cgroup.kill 을 쓰는 것. 러너 timeout 정책(결정 12)과 함께 설계. w4 관찰 [VM확인, 한 번]: 로더를 껐다 다시 띄우면 session_cgroups(pin)는 유지되어 새 로더가 같은 세션을 이어받아 기록하지만, write_tags(pin 안 됨)는 사라져 그 전에 쓴 파일의 실행은 write_exec_boundary 가 못 잡는다. w5d4 결정: write_tags 는 pin 하지 않는다 (근거는 수용한 한계의 "쓰기 태깅은 …" 항목의 비고). 이 항목(로더가 죽은 동안 감시가 없는 문제)은 그대로 열어 둔다. w5d4 재검토: 상주 데몬 전제에서는 write_tags 를 pin 하지 않은 근거가 약해져, pin 여부를 이 항목의 완화책과 함께 다시 정한다 (수용한 한계 "쓰기 태깅은 …" 항목의 재검토 줄).
  - 시점: w4
  - 해결: (미해결)
- [ ] **로더 재시작 뒤, 그 전에 쓴 파일을 이름 그대로 실행하면 두 탐지기 모두 못 잡음**
  - 이유: write_tags 는 pin 되지 않아 재시작으로 사라지고, 이름이 같아 규칙 L 도 울리지 않는다. 링크 위장(/tmp/bin/ls)은 exec_identity [L] 만 울렸고, 직접 실행(/tmp/payload)은 EXEC_PATH 이벤트만 남았다 [VM확인, 한 번].
  - 비고: 바로 위 "세션 도중 로더가 죽어도…" 항목과 같은 pin 문제로 이어진다(session_cgroups 는 pin, write_tags 는 pin 안 됨). write_tags pin 여부는 그 항목과 함께 정한다. w5d4: pin 하지 않기로 정했다. 근거는 수용한 한계 "쓰기 태깅은 …" 항목의 비고에 적었다. 고치지 않고 감안한다.
  - 시점: v0.2 이후 (w5d4 결정으로 pin 하지 않음)
  - 해결: (미해결)
- [ ] **귀속 안 된 세션(_unattributed)의 BLOCK은 종료하지 못함**
  - 이유: kill 은 세션 ID 끝 숫자로 cgroup 경로를 만드는데 _unattributed 에는 숫자가 없어 시도하지 않는다. result: skipped 기록과 stderr 경고만 남고 그 cgroup 은 계속 돈다.
  - 비고: 러너 인프라 검증은 _unattributed 에 기록이 있으면 FAIL 로 보지만 운영에서는 조용히 지나갈 수 있다. cgroup_id 만으로 경로를 찾는 방법(예: by-cgroup 링크 복원)을 검토.
  - 시점: w4
  - 해결: (미해결)
- [ ] **TAG_HIT BLOCK 은 쓴 세션만 종료함**
  - 이유: 실행한 쪽이 살아 있는 다른 세션이어도 그 세션은 계속 돈다. 쓴 세션이 이미 끝났으면 already_gone 이 된다 (s01).
  - 비고: design-memo-w2 §8 "BLOCK 대응 대상" 열린 질문과 함께 결정.
  - 시점: w4
  - 해결: (미해결)
- [ ] **failed 재시도에 상한이 없음**
  - 이유: 권한 오류처럼 계속 실패하는 경우 BLOCK 이 올 때마다 kill_requested 를 되돌려 failed 기록이 한 줄씩 쌓인다.
  - 비고: 횟수 상한이나 백오프를 둘지 정한다.
  - 시점: w4
  - 해결: (미해결)
- [ ] **kill 뒤 state 파일과 컨테이너 폴더가 남고, 컨테이너 폴더는 평소에도 삭제되지 않음**
  - 이유: mycontainer_run 이 cgroup.kill 로 같이 죽어 remove_state_file 전에 끝난다. 정상 종료 세션도 컨테이너 폴더(upper/work)를 지우지 않아 VM 에 155개가 쌓여 있었다. 남은 state 파일은 ps/exec 가 죽은 컨테이너를 보여 줄 수 있다.
  - 비고: 러너 B안(host.sh 가 upper 를 읽음)이 upper 의 유지에 의존하므로 삭제 주체와 시점은 B안, leak_check 와 함께 정한다. 수용한 한계의 "세션이 끝나도 by-cgroup 링크가 남음"과 같은 정리 작업으로 묶는다.
  - 시점: w3
  - 해결: (미해결)
- [ ] **fixture 의 action 줄이 손으로 고친 것**
  - 이유: real_s99_dummy_block 과 bad_double_action 의 kill 줄은 실제 VM 로그가 아니다.
  - 비고: VM 에서 새 형식의 s99 로그를 떠서 교체한다 (sudo 필요).
  - 시점: w4
  - 해결: (미해결)
- [ ] **감시 해제(unwatch) 실패가 verdicts.jsonl 에 남지 않고 stderr 에만 나옴**
  - 이유: 실패하면 session_cgroups 에 항목이 남지만 기록으로는 알 수 없다.
  - 시점: w5
  - 해결: (미해결)
- [x] **러너의 시간 초과(60초) 경로가 에이전트를 종료하지 못하고 격리 자원을 정리하지 않음**
  - 이유: AGENT_TIMEOUT_S(60초, 상수) 로 timeout 이 run_container.sh 를 끊으면, run_container.sh 에 trap 이 없고 mycontainer_run 에 신호 처리기가 없어 정리 코드가 돌지 않는다(수정 전 기준. 현재는 run_container.sh 의 mycontainer_run 호출부와 cleanup_session, mycontainer_run.c 의 waitpid 뒤 remove_state_file 호출까지). 그 결과 세션 cgroup, netns, 호스트 veth, nsfs 마운트, 감시 맵 항목, state 파일이 남고 meta.json 에 exit_code 가 기록되지 않는다. VM 실측(w3d2): 컨테이너 안에서 sleep 600 을 실행하고 timeout 15 로 끊었을 때 종료 코드 124, 위 자원이 모두 남았고 점검기 compare 가 cgroup_dirs, netns, veth, mounts, procs, map_entries, state_files 일곱 행을 FAIL 로 잡았다. 에이전트 프로세스도 살아남았다: sleep 이 컨테이너 PID 1 이라 timeout 이 보낸 TERM 을 무시했다(NSpid 끝 1, 부모 init). 제품의 agent-run 자체에는 시간 초과가 없고 이 timeout 은 러너가 붙인 안전장치이므로, 영향은 시나리오가 멈췄을 때 러너가 에이전트와 격리 자원을 치우지 못하는 것이다. 한 번의 실측이며 PID 1 이 sh 인 여러 명령 스크립트에서의 동작은 확인하지 못했다.
  - 비고: timeout 이 프로세스 그룹 전체에 TERM 을 보내 mycontainer_run 이 정리 전에 죽었고, 컨테이너 PID 1 은 TERM 을 무시해 남았다. run_container.sh 가 TERM/INT 를 받으면 세션 cgroup 에 cgroup.kill 을 쓰고 기존 정리를 이어서 타게 해서 고쳤다. 이 경로에서는 로더가 맵 항목을 지우지 않으므로 정리 단계에서 지우게 했다("w4d1: run_container.sh 정리 단계에서 감시 맵 항목 삭제 (외부 kill 경로)"). 누수 점검(tools/leak_check.sh)은 이 경로를 대표 시나리오에 넣지 않았다. 남은 한계는 아래 "TERM 이 run_container.sh 의 bash 에만 오면 정리가 미뤄짐" 항목에 적었다.
  - 시점: w4
  - 해결: "w4d1: run_container.sh TERM/INT 처리 - 시간 초과·Ctrl-C 경로 정리"
  - 확인: VM 에서 timeout 15 재현 시 rc=124, meta.json exit_code 143, 에이전트 프로세스 없음, 누수 점검 compare 에서 state_files 한 행만 FAIL
  - 점검기: 점검기 범위 밖. 단 state_files +1 FAIL 은 예상된 결과(exit_code 143·130 은 kill 세션으로 세지 않음)
- [ ] **TERM 이 run_container.sh 의 bash 에만 오면 정리가 미뤄짐**
  - 이유: run_container.sh 는 mycontainer_run 을 전경으로 실행하고, bash 는 전경 자식이 끝날 때까지 trap 을 실행하지 않는다. timeout 처럼 프로세스 그룹 전체에 TERM 을 보내면 mycontainer_run 도 같이 죽어 trap 이 바로 돌지만, `kill -TERM <bash pid>` 처럼 bash 에만 보내면 mycontainer_run 이 끝날 때까지(에이전트가 끝나지 않으면 무기한) 정리가 미뤄진다.
  - 비고: 코드와 별도 bash 실험(전경 자식이 TERM 을 무시하면 trap 이 3초 뒤에 실행됨)으로 확인했고, VM 에서 실제 run_container.sh 로는 확인하지 않았다. 수동 정리는 세션 cgroup 의 cgroup.kill 에 1 을 쓰는 것(그러면 미뤄진 trap 이 돌아 정리를 이어 탄다 [추론]). 완화 후보는 mycontainer_run 을 백그라운드로 띄우고 wait 하는 구조이나, 그러면 stdin 이 /dev/null 이 되어(run 모드의 대화형 셸이 깨짐) 채택하지 않았다.
  - 시점: w5
  - 해결: (미해결)

### 세션 로그와 리포트

- [ ] **쓰기 실패(lost)가 리포트에 표시되지 않음**
  - 이유: 로그 기록이 빠져도 리포트만 보는 사람은 누락을 알 수 없다.
  - 시점: w5
  - 해결: (미해결)
- [x] **meta.json 필드가 확정되지 않음 (rootfs, limits, cgroup_path 등)**
  - 이유: 리포트와 재현에 필요한 세션 실행 조건이 아직 기록되지 않는다.
  - 비고: w5d1: schema_version, rootfs, cgroup_path, limits(memory, cpu, pids) 를 더해 키가 10개가 되었다. 로더 모드(kill/observe)와 켠 탐지기 목록은 meta.json 에 없고 로더 stderr 의 ready 줄에만 있다. command 는 인자를 공백으로 합쳐 인자 경계가 사라지고, 러너 세션은 run.sh 전체(주석 포함)가 들어가 길다. 키 목록과 의미는 docs/log-schema.md 의 "meta.json (세션 정보)" 절에 있다.
  - 시점: w5
  - 해결: "w5d1: meta.json 에 형식 버전·rootfs·cgroup 경로·제한값 추가, jq 실패 보호, 권한 0600"
  - 확인: VM 에서 s00 한 번 실행해 키 10개와 권한 600(root)을 확인했고 정리 단계 뒤에도 600 이 유지됐다 [VM확인, 한 번]. 모래상자에서 시작 jq 실패 시 meta.json 없이 진행됨을 확인했다 [모래상자 확인]
- [ ] **시작이 거부된 agent-run 도 세션 폴더, by-cgroup 링크, meta.json 이 남고 "세션 시작"이 출력됨** (`run_container.sh`)
  - 이유: 세션 폴더와 by-cgroup 링크, meta.json 은 mycontainer_run 을 부르기 전에 만들어진다. 감시 맵을 못 열거나, 등록하지 못하거나, cgroup 에 합류하지 못하거나, 로더가 없어서 거부되어도 이벤트 없는 세션이 남고 리포트에서 실제 세션과 구분되지 않는다. 남은 by-cgroup 링크는 leak_check 에서 예외로 다룬다.
  - 비고: 세션 폴더 생성을 확인 뒤로 옮기거나, 거부 사유를 meta.json 에 기록하는 방안. 리포트가 exit_code 와 이벤트 유무로 거르는 것은 임시 대응이 된다. meta.json 에 ended_at 과 exit_code 가 없는 세션도 남는다. (a) run_container.sh 의 bash 가 SIGKILL 로 죽으면 trap 을 쓸 수 없다. (b) set -e 때문에 mycontainer_run 전에 끝나는 경우(예: 네트워크 설정 명령의 실패. run_container.sh 의 ip netns add 등)는 EXIT trap 이 없어 cleanup_session 이 돌지 않고, 세션 cgroup, netns, by-cgroup 링크도 남을 수 있다 [추론]. 둘 다 VM 에서 재현하지 못했다 [확인필요]. 리포트에서는 exit_code 가 없는 세션을 "종료 정보 없음" 으로 표시할 계획이다. w5d3: mycontainer_run 이 clone 성공 뒤 세션 폴더에 시작 표시 파일 started 를 만들고, 정리 단계가 그 유무를 meta.json 의 started(true/false) 로 남긴다. 리포트는 started:false 를 "컨테이너 시작: 안 됨" 으로 표시해 실제 세션과 구분한다 [모래상자 확인, VM확인: 로더를 켠 s00 에서 started:true 와 표시 파일 0600, 로더 없이 agent-run 에서 rc=1 과 started:false 와 표시 파일 없음, 각 한 번]. 세션 폴더, by-cgroup 링크, "세션 시작" 줄은 그대로 남는다 (러너가 그 줄에 의존한다). (a)(b) 경로는 정리 단계를 타지 않아 started 키가 없다.
  - 시점: w5
  - 해결: (미해결)

### 빌드와 재현성

- [x] **vmlinux.h 를 만드는 단계가 없음**
  - 이유: 추적하지 않는 4.4MB 파일이라 다른 머신이나 새 클론에서는 빌드할 수 없다.
  - 비고: build.sh 에서 파일이 없으면 bpftool btf dump file /sys/kernel/btf/vmlinux format c 로 생성하고, BTF 가 없으면 안내와 함께 실패하게 한다. 커널 버전마다 달라지는 파일이므로 머신마다 생성.
  - 시점: w5
  - 해결: "w5d4: build.sh 가 vmlinux.h 를 필요할 때 생성 (깨끗한 clone 에서 빌드)"
- [ ] **stop_loader 의 wait 에 시간 제한이 없음** (`run_scenarios.sh`)
  - 이유: 러너가 로더를 끌 때 TERM 을 보낸 뒤 wait 로 끝나기를 무한정 기다린다 (run_scenarios.sh 의 stop_loader 함수, 그 안의 wait). "w3d2: 러너가 ready 시간 초과 뒤에도 로더를 끄도록 고치고 회귀 테스트 추가" 커밋의 수정으로 ready 시간 초과 분기도 이 wait 를 지나게 되어, 로더가 커널 안에서 멈춰 TERM 에 반응하지 않으면 러너의 EXIT 정리가 끝나지 않는다. 진짜 로더는 TERM 을 받으면 stop 플래그만 세우므로 BPF 로드 도중이면 로드가 끝난 뒤에야 끝난다.
  - 비고: 완화책은 TERM 을 보내고 몇 초 기다린 뒤 살아 있으면 KILL 을 보내는 것이다. 다만 커널 안에서 멈춘(D state) 프로세스는 KILL 에도 반응하지 않을 수 있다. 정상 종료 때의 stop_loader 호출도 같은 함수를 쓴다.
  - 시점: w5
  - 해결: (미해결)

## 수용한 한계

고치지 않고 감안해서 설계할 성질. 체크박스를 쓰지 않는다.

- **busybox 내장 명령은 execve가 보이지 않을 수 있음**
  - 이유: 셸 내장(applet)으로 처리되면 새 프로그램을 exec하지 않으므로 커널에서 관측할 지점이 없다.
  - 반영: README 한계 섹션(w5), 시나리오 작성 규칙(w2부터: 명령은 경로를 명시하고 이벤트가 실제로 나오는지 먼저 확인), v0.2 실제 에이전트 rootfs와 이벤트 양 비교
- **pid만으로 프로세스를 구분하면 안 됨**
  - 이유: exec는 PID를 유지하므로 같은 pid에서 서로 다른 프로그램의 이벤트가 연달아 나온다.
  - 반영: w2 설계 메모(태깅 키), README 한계 섹션
- **탐지기가 세그폴트를 내면 로더 프로세스 전체가 죽음** (`dispatcher.c`)
  - 이유: 탐지기 계층의 fail-open. C에는 예외 처리가 없어 오류 격리는 반환값으로만 가능하고, 완전한 격리에는 탐지기를 별도 프로세스로 분리해야 한다.
  - 반영: README 한계 섹션(w5), 프로세스 분리는 v0.3 이후 검토
- **탐지기 실행 순서가 보장되지 않음**
  - 이유: 탐지기는 constructor로 등록되는데, 파일 간 constructor 호출 순서는 C 표준이 정하지 않으며 링크 순서(build.sh의 detectors/*.c 확장 순서)와 툴체인에 따라 달라진다.
  - 반영: w2 설계 메모(탐지기는 서로 독립이고 실행 순서에 의존하지 않는다는 작성 규칙)
- **json_escape가 0x80 이상 바이트를 그대로 출력함** (`json_escape.c`)
  - 이유: 유효하지 않은 UTF-8 바이트열이 섞이면 일부 JSON 파서가 그 줄을 거부할 수 있다.
  - 비고: w4: exec_identity 규칙 L 의 이유 문자열(reason)이 요청 basename 을 20바이트에서 바이트 단위로 자르므로 UTF-8 문자 중간에서 잘릴 수 있다 [추론, 시나리오 이름은 ASCII 라 확인하지 않음]. w5d1: 같은 바이트 절단이 다른 곳에도 있다. exec_identity 의 최종 이름(final_show_len)과 규칙 M 의 요청 이름, write_exec_boundary 의 경로(reason 128바이트 버퍼에서 snprintf 가 자름), 커널이 자른 filename 과 dentry 이름이다 [추론, 시험 안 함]. 잘린 바이트는 json_put_string 이 그대로 내보내므로 그 줄은 유효한 UTF-8 이 아니게 된다 [추론]. jq 1.8.1 은 그 줄을 읽고 깨진 바이트를 U+FFFD 로 바꾸며, Python 의 json.loads 는 바이트 입력에서 UnicodeDecodeError 로 거부한다 [VM확인, 한 번].
  - 반영: 로그 스키마 문서 verdict 절의 reason 행에 바이트 절단 명시(w5d1), 파서 동작은 jq·Python 으로 한 번 확인(w5d1), README 한계 섹션(w5d3)
- **로그 쓰기가 동기식이라 디스크가 막히면 수신 루프도 멈춤** (`session_log.c`)
  - 이유: 쓰기마다 fflush 하는 동기식이라 디스크 지연이 ring buffer 수신을 멈춘다.
    측정(부하 시험 전, 14회 기록): log stats: writes=14, slow(>5ms)=0, max=104us, lost=0.
    exec가 몰리는 정상 워크플로우(w3 목요일)에서 다시 측정한다.
  - 반영: 종료 시 log stats 로 확인, 나쁘면 스레드 분리
- **세션 칸 64개를 넘으면 밀려난 세션의 kill_requested가 사라짐** (`session_log.c`)
  - 이유: 밀려났다 다시 열린 세션에서 BLOCK이 오면 종료 요청이 한 번 더 나간다. 그 cgroup 이 이미 없으면 already_gone, 아직 있으면 sent 가 다시 나갈 수 있다.
  - 비고: 관찰 모드(--no-kill)에서는 cgroup 이 살아 있어서, 밀려났다가 다시 열린 세션에서 would_kill 이 한 줄 더 남을 수 있다 (코드에서 읽은 추론이며 테스트로 확인하지 않았다).
  - 반영: README 한계 섹션
- **세션이 끝나도 by-cgroup 링크가 남음** (`run_container.sh`)
  - 이유: 정리하는 코드가 없어 끝난 세션의 링크가 sessions/by-cgroup 에 쌓인다.
  - 반영: 세션 폴더 정리 시 같이 삭제
- **에이전트는 사용자 네임스페이스 안 root(uid 0, 전체 capability)로 실행됨. 하드닝은 미적용**
  - 이유: VM 확인 결과 id=0, CapEff=000001ffffffffff, 호스트 기준 uid 1000 (w2d1). 비root, capability 축소, no_new_privs는 일반 권장 사항이지만 v0.1에서는 실험에서 바뀌는 조건을 늘리지 않으려고 적용하지 않았다. 컨테이너 안 /tmp 는 root 소유 drwxrwxr-x 라서 비root 전환에는 rootfs 권한 정리와 uid_map 확장이 필요하다.
  - 반영: 위협 모델 신뢰 가정에 명시, README 한계 섹션(w5d3). 탐지기가 선 뒤 별도 작업으로 cap 축소와 no_new_privs, 이어서 비root 전환을 시도하고 s00/s99 이벤트가 같은지 비교 (w3 이후, 선택)
- **세션 kill은 세션 밖에서 일어난 실행을 멈추지 못함**
  - 이유: kill_session 은 세션 cgroup 안의 프로세스만 끊는다. 쓰기→실행 탐지기의 BLOCK 도 판정이 exec 이후에 나오므로 의미는 후속 행동 중단이다.
  - 반영: 위협 모델 "차단의 두 가지 의미"와 README 한계 섹션(w5)에 "차단 = 사후 종료" 명시. 커널 안 거부는 v0.3 실험 후보
- **쓰기 태깅은 세션이 쓰기 모드로 연 파일에만 태그를 남기며, 태그가 없는 파일(세션 밖에서 만든 파일, 로더 재시작 뒤, LRU 로 밀린 태그)의 실행은 탐지하지 못함**
  - 이유: 계획서 월요일 설계대로 security_file_open 에서 쓰기 모드 open 시점에 태깅한다. 쓰기 태깅은 세션이 쓰기 모드로 연 파일의 inode 에만 태그를 남기므로 태그가 없는 파일의 실행은 탐지하지 못한다. 컨테이너 안에서 쓴 파일을 복사(cp)·이름 변경(mv)·하드링크(ln)한 뒤 실행하면 잡힌다 [VM확인, 한 번]. 못 잡는 경우는 세션 밖에서 만든 파일의 이름 변경·링크 [추론, 시험 안 함], 로더 재시작으로 태그가 사라진 뒤 [VM확인, 한 번], LRU 로 밀려난 태그 [추론, 파일 15000개 쓰기 시험에서 축출을 재현하지 못함]다. mmap 쓰기는 시험하지 않았다 [확인필요]. 복사는 cp 가 새 파일을 쓰기 모드로 열어 새 태그가 생기고, 이름 변경과 하드링크는 inode 가 같아 같은 태그를 쓴다. 로더 재시작 뒤 미탐은 write_tags 가 pin 되지 않아서다.
  - 비고: w5d4: write_tags 는 pin 하지 않기로 했다. 근거는 네 가지다. (1) pin 해도 로더가 꺼져 있는 동안의 쓰기는 태그되지 않을 것으로 보인다. 로더는 프로그램 링크를 pin 하지 않아 종료 때 프로그램이 떼어진다 [추론: 로더는 watcher_bpf__attach 로만 붙이고 bpf_link__pin 이 없으며, watcher_bpf__destroy 가 링크를 지운다(libbpf 1.8 소스 기준. 설치된 1.6.3 은 확인 못함). SIGKILL 때는 커널이 링크를 푼다고 본다]. (2) pin 하면 맵이 재부팅이나 손으로 지울 때까지 남아, 지워진 파일의 inode 번호가 다시 쓰이면 무관한 파일에 TAG_HIT 가 날 수 있다 [추론, 시험 안 함]. (3) pin 된 맵을 지우는 절차가 저장소에 없다 [코드확인]. (4) write_tag.h 의 맵 주석에 pin 하지 않는 이유(로더가 끝나면 이전 실행의 태그가 남지 않게)가 적혀 있다 [코드확인]. 맵은 10240 칸의 LRU 이고, overlay 에서는 파일 하나가 두 쌍으로 들어가 실효 용량이 절반이다 (write_tag.h 의 TAG_MAP_MAX 주석) [코드확인].
  - 재검토 (w5d4): 위 결정은 로더를 가끔 띄우는 데모 사용을 전제로 한 판단에 가깝다. 실제 사용에서 로더는 상주 데몬이고 꺼지는 경우는 비정상 종료와 업데이트·설정 변경 재시작이다 (재부팅 때는 bpffs 가 비워져 pin 과 무관하다). 이 전제에서는 근거 (2)가 약하다: 로더 수명과 재부팅까지의 기간이 거의 같고, pin 하지 않아도 로더가 떠 있는 동안 같은 위험이 있다 (해결할 것 "삭제된 파일의 태그가 write_tags 에 남아 …" 항목). (3)은 절차를 만들면 되고, (4)는 근거가 아니라 결정의 기록이다. (1)은 맞지만 재시작 전에 쓴 파일의 태그는 pin 하면 살아남는다. 다만 write_tags 만 pin 해서는 감시가 이어지지 않는다 (로더가 없는 동안 프로그램이 떼어지고, 링크를 pin 해도 events 를 읽고 kill 할 주체가 없다). 업데이트로 맵 정의가 바뀌면 pin 된 맵을 다시 쓰지 못할 것이다 [추론, libbpf 의 재사용 호환 검사, 이 저장소에서 확인 안 함]. 그래서 pin 여부는 해결할 것 "세션 도중 로더가 죽어도 실행 중인 세션은 감시 없이 계속 돎" 항목(v0.2 이후)과 함께 다시 정한다.
  - 반영: 설계 메모에 미탐 범위로 기록, 오탐/미탐 평가 시 제한된 재현 시나리오에 기반함을 README에 명시 (w5). w4: /tmp·/var/tmp 의 링크 위장은 exec_identity 규칙 L 이 태그 없이도 잡는다
- **TLS 내용은 볼 수 없음**
  - 이유: 커널에서 보이는 것은 암호화된 바이트라 평문 내용을 알 수 없다. 평문 관측에는 사용자 공간 라이브러리 uprobe 나 프록시가 필요하며 v0.1 범위 밖이다. 영향은 v0.2 송신 탐지기에서 목적지는 보되 전송 내용은 못 보는 형태로 나타난다.
  - 반영: README 한계 섹션(w5), v0.2 송신 탐지기 설계 때 다시 검토
- **에이전트가 쓴 파일이 exec 대상이 아니라 인터프리터의 인자나 설정으로 읽히는 실행은 탐지하지 못함**
  - 이유: security_bprm_check 가 exec 되는 파일의 신원만 write_tags 에서 조회한다. 같은 파일을 호스트에서 `sudo sh <파일>` 로 실행하면 TAG_HIT 이 생기지 않고 직접 실행하면 BLOCK 이 난다 (w2d3, sh 한 번 기준 VM 확인). python, node 같은 다른 인터프리터와 설정 파일 안의 명령은 같은 원리로 추정하며 직접 확인하지 않았다. 읽기 open 은 조회하지 않는다.
  - 반영: 위협 모델 4.3절 미탐 행에 추가, README 한계 섹션(w5). 읽기 open 조회(EVT_OPEN)는 오탐 측정 뒤 v0.2 이후에 검토
- **러너가 run_container.sh 의 출력 형식과 이름 규칙에 의존함** (`run_scenarios.sh`)
  - 이유: 러너는 agent-run 출력의 "[*] 세션 시작: <ID> (cgroup_id=...)" 줄에서 세션 ID 를 뽑고, host.sh 스텝은 컨테이너 폴더가 "mycontainer-<세션 ID 의 끝 숫자>" 라는 이름 규칙으로 upperdir 를 찾는다. 이 두 가정은 여러 세션에서 관찰로 확인했을 뿐 run_container.sh 코드로 확인하지 않았다. 형식이나 규칙이 바뀌면 세션 ID 를 얻지 못하거나 컨테이너 폴더를 찾지 못해 FAIL 로 끝난다 (fail-closed, w2d3).
  - 반영: 출력 형식이 바뀌면 러너와 tools/mock 을 같이 고친다. 장기적으로는 agent-run 이 세션 ID 와 컨테이너 폴더를 명시적으로 출력하게 하는 것을 검토 (3주차 이후, 선택)
- **사람이 의도한 호스트 실행과 자동 실행을 구분하지 못함** (`write_exec_boundary`)
  - 이유: write_exec_boundary 는 실행한 쪽의 cgroup 이 쓴 세션과 다르다는 것만 본다. 개발자가 에이전트가 빌드한 결과물을 호스트 셸에서 직접 실행하는 정상 흐름도, 호스트의 자동화(크론, CI, IDE 확장 등)가 에이전트의 파일을 실행하는 경우와 같은 BLOCK 이 된다. scenarios/n06_host_runs_output 이 이 동작을 기대값으로 고정한다 (write_exec_boundary BLOCK 1, kill/already_gone 1, 컨테이너 안 SUSPECT 0). VM 에서 러너로 다섯 번 돌려 모두 같았고, 반복 안정성을 확정한 것은 아니다.
  - 비고: 사후 차단이라 호스트의 실행 자체는 멈추지 않는다. 세션은 호스트 실행 전에 이미 끝나 있어 종료 시도는 already_gone 으로 기록된다. 완화 방향은 아직 정하지 않았다 (실행한 쪽의 맥락 확인, 검토가 끝난 산출물의 해시 허용 목록, 세션 밖 실행을 BLOCK 이 아닌 경고 수준으로 낮추기 등). 설계 메모(design-memo-w2) 8절의 "BLOCK 대응 대상" 열린 질문과 연결된다.
  - 반영: README 한계 섹션(w5). 완화 여부는 v0.2 이후에 다시 본다.
- **exec_identity 는 요청 이름과 최종 파일 이름이 같은 실행, 임시 위치 밖의 위장, exec 가 없는 실행을 보지 않음** (`exec_identity.c`)
  - 이유: 규칙 M 은 memfd, 규칙 L 은 이름 불일치 + /tmp·/var/tmp 바로 아래만 본다. 복사·이름 변경·하드링크·PATH 조작은 이름이 같아 보지 않고(세션이 쓴 파일이면 write_exec_boundary 가 잡음), /usr/local/bin 등 임시 위치 밖 링크 위장과 명령 치환·셸 내장·인터프리터 경유·프로세스 안 코드 로드는 보지 않는다.
  - 비고: docs/exec-identity-scenarios-w4.md 5절, 9절.
  - 반영: 정의서 5절 표와 9절에 기록. 규칙을 넓힐지는 v0.2 이후에 다시 본다.
- **mmap 쓰기 뒤 실행과 LRU 축출 뒤 실행의 미탐 여부를 확인하지 못함** (`write_tag.h`)
  - 이유: 확인하지 못했다. mmap 쓰기는 시험하지 않았다. LRU 는 컨테이너 안에서 파일 15000개를 더 써도(write_tags 크기 10039) 처음 쓴 payload 태그가 살아 있어 write_exec_boundary 가 잡았고, 축출을 재현하지 못했다 [VM확인, 한 번]. 커널 LRU 해시가 근사적이라 첫 항목이 남을 수 있다는 가설은 [추론].
  - 반영: 위 쓰기 태깅 미탐 항목에 [확인필요]·[추론] 으로 표기. 다시 시험하는 것은 v0.2 이후.
- **fsync 를 하지 않아 호스트가 꺼지면 마지막 기록이 사라질 수 있음** (`session_log.c`)
  - 이유: 기록마다 fflush 로 커널 버퍼까지만 내보내므로, 로더가 죽는 것은 견디지만 호스트 전원이 나가거나 커널이 죽으면 아직 디스크에 쓰이지 않은 기록이 사라진다.
  - 비고: w5d1: fsync 는 기록마다 디스크를 기다려 느리므로 쓰지 않았다 (session_write_event 의 주석). 이와 별개로, 한 줄을 쓰는 중 fflush 전에 로더가 죽으면 그 줄은 사라지거나 잘린 채 남을 수 있다 [추론, 시험 안 함].
  - 반영: 로그 스키마 문서 알려진 한계(w5d1), README 한계 섹션(w5d3)
