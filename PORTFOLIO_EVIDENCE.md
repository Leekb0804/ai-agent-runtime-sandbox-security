# 포트폴리오 근거 정리 (eBPF 기반 AI 에이전트 런타임 감시 도구)

자기소개서와 면접 준비용으로 이 저장소에서 **확인되는 사실만** 모은 문서다. 코드는 고치지 않았다.

- 기준: 커밋 `6383e13` (w5d3, `main` HEAD). 작업 트리에 커밋하지 않은 변경(meta.json `started` 키 추가 등 7개 파일)이 있었지만 이 문서의 근거에서는 뺐다.
- 역할 표현(유지할 것): **구현은 AI 도구와 협업했고, 나는 설계 판단, VM 실행, 검증을 맡았다.**
  - 저장소 안의 근거: 설계 메모에 결정 주체가 따로 적혀 있다. `docs/design-memo-w2.md` 결정 4의 "(사용자 결정)", 결정 9의 "사용자 확정", 8절의 "문제 제기(사용자)". 같은 문서 머리말은 "[추론] Claude(채팅)의 판단", "[VM확인] 사용자 VM 출력으로 확인된 것"으로 표기를 나눈다.
- 표기
  - **[재현함]**: 이 문서를 만들면서 root 없이 직접 실행해 같은 값을 얻음 (HEAD 사본에서 실행)
  - **[코드 확인]**: 소스의 상수나 로직에서 직접 읽음
  - **[기록만 · 미확인]**: 문서나 커밋 메시지에 VM 실측으로 적혀 있지만, 원본 로그가 저장소에 없거나 root·VM이 필요해 이번에 재현하지 못함. 숫자는 원본 그대로 옮겼다

---

## 0. 한눈에 보기

| 항목 | 값 | 근거 |
| --- | --- | --- |
| 기간 | 5주차(w1d0 ~ w5d3), 커밋 94개 | `git log --oneline \| wc -l` |
| 구조 | 커널 eBPF 관측 → 로더 → 디스패처 → 탐지기 → 판정 수집기 → 세션 로그와 kill | `docs/design-memo-w1.md` 2절 |
| 실제 탐지기 | `write_exec_boundary`(쓰기→실행), `exec_identity`(memfd 실행, 링크 위장) | `src/loader/detectors/` |
| 시나리오 | 공격 s00~s08(9개), 정상 n01·n03~n06(5개), 배관 검증 s99, 모두 15개 | `scenarios/` |
| root 없이 도는 시험 | 16개 묶음 모두 통과 | [재현함] `tools/run_unit_tests.sh` |
| 오탐 | 정상 시나리오 5개 중 BLOCK은 n06 1건(알려진 오탐) | `docs/false-positive-table.md` |
| 한계 목록 | "해결할 것" / "수용한 한계" 두 구역, 항목마다 이유·시점·해결 줄 | `docs/week1-notes.md` |

---

## A. 직무 역량과 연결되는 근거

### A-1. 이상 징후 탐지와 원인 분석

#### (1) 탐지 지연 측정

무엇을 했나: 살아 있는 세션(s04)에서 호스트가 에이전트가 쓴 파일을 실행했을 때, 실행부터 세션 종료까지 걸린 시간을 구간별로 나눠 쟀다. 측정값 안에 측정 도구 자체의 지연이 섞여 있다는 것도 찾아냈다.

| 근거 | 위치 |
| --- | --- |
| 측정 도구 | `tools/live_latency.sh` (구간: 전체, 실행→HIT, HIT→kill 요청, kill 요청→종료) |
| 러너 연결 | `run_scenarios.sh:608-623` (라운드마다 `latency.tsv`), `:1336-1338` (요약) |
| 커밋 | `253de48` "w3d2: 신호(INT/TERM) 때 정리 후 종료(130/143)와 러너 지연 측정(tools/live_latency.sh) 추가" |
| 해석 기록 | `docs/design-memo-w1.md:145` |

수치(원본 그대로):

- s04 단건 전체 105 ms [기록만 · 미확인]
- 10회: 전체 최소/중앙/최대 101/102/104 ms, 실행→HIT 1/1/3, HIT→kill 요청 0/0/0, kill 요청→종료 100/100/102 [기록만 · 미확인] (커밋 `253de48` 본문)
- 원인 분석: "uutils coreutils 0.8.0 의 timeout 은 바로 끝나는 명령도 약 100 ms 뒤에 반환한다 [VM확인, 2026-10-25: `timeout 10 true` 0.103~0.104 s, `true` 단독 0.000 s]". 그래서 101/102/104 ms 중 약 100 ms는 측정 도구의 지연이고 **값은 상한**으로 읽는다고 적었다 [기록만 · 미확인]
- w5 fixture 한 세션(s04): TAG_HIT 기록 시각과 kill 기록 시각이 둘 다 `logged_at_ms 1793724943289` 라서 HIT→kill 요청은 0 ms다. BLOCK 이유는 "세션 밖 실행, 쓴 지 0.017초" [재현함, 한 세션]

면접에서 쓸 말: "측정값을 그대로 믿지 않고, 측정 도구가 더한 지연을 따로 재서 빼냈다. 그래서 결과를 상한으로 보고했다."

#### (2) "탐지기 교체"에 해당하는 근거

저장소에는 "탐지기 교체"라는 표현이 없다. 이 말에 맞을 만한 사실은 아래 세 가지다. 자기소개서에 쓸 때는 어느 쪽을 말하는지 정해서 써야 한다.

| 후보 | 사실 | 근거 |
| --- | --- | --- |
| (a) exec 후킹 지점 교체 | `sched_process_exec`를 버리고 `security_bprm_check`로 정했다. 이유: 스크립트를 실행하면 `sched_process_exec`는 인터프리터(busybox, inode `2097917`)를 보여 줘서 쓴 파일과 연결되지 않았다 [기록만 · 미확인] | `docs/design-memo-w2.md` 결정 2, 4.1절 표 / 코드 `src/bpf/tag_hit.h:17` `SEC("fentry/security_bprm_check")` [코드 확인] |
| (b) 더미 탐지기 → 실제 탐지기 | 1주차 배관 검증용 더미 탐지기가 운영 로더에서 같이 돌았다. 그래서 `test_only` 표시와 `--detectors` 옵션을 넣어, 기본값으로는 실제 탐지기만 켜지게 했다 | `src/loader/detectors/dummy_block.c:54`, `dummy_suspect.c:53` (`.test_only = 1`), `src/loader/dispatcher.c:109`, 커밋 `0f833a7` |
| (c) 탐지기가 바뀌어도 시험이 유지되는 구조 | 판정기는 양성 검사를 이벤트(커널이 본 사실)로 하므로, 탐지기를 빼도 시나리오가 깨지지 않는다 | `tools/judge.sh:17-18`, `:44-46` |

#### (3) overlayfs 이중 키 문제

무엇이 문제였나: 쓰기 태그를 `(s_dev, i_ino)`로 붙였는데, overlayfs에서는 쓰기 open 한 번이 overlay 층과 실제 파일시스템 층에서 두 번 걸린다. 그래서 컨테이너 안에서 실행할 때와 호스트에서 실행할 때 서로 다른 키로 조회된다.

해결: 두 쌍을 모두 저장한다. 맵 크기 10240의 실효 용량은 파일 약 5000개로 줄어든다고 문서와 코드 주석에 적었다.

| 근거 | 위치 |
| --- | --- |
| 결정 | `docs/design-memo-w2.md` 결정 3 |
| 실험 | `docs/design-memo-w2.md` 4.1절: 쓰기 open이 `(40, ino)`, `(265289730, ino)` 두 쌍으로 찍힘. 호스트 실행은 `dev=265289730 ino=3549432`, 실행자 cgroup `304085` [기록만 · 미확인] |
| C 프로브 확인 | 4.2절: 호스트 실행 `exec_cgroup_id=304085`, `cgroup_id=343470`, `dev=265289730`. 세션이 끝나고 약 31초 뒤의 호스트 실행도 쓴 세션 로그에 들어감. `ts_ns - tag_ts_ns` 약 31.4초 [기록만 · 미확인] |
| 코드 | `src/bpf/write_tag.h:16-17` ("overlay 에서는 파일 하나가 두 쌍으로 들어가 실효 용량은 절반이다", `TAG_MAP_MAX 10240`) [코드 확인] |
| 커밋 | `9a30829` "w2d1: 쓰기 태깅 프로브(write_tags 맵) 추가" (본문: "overlayfs 에서는 한 파일이 두 쌍으로 저장된다") |
| 남은 의문 | `dev=40` 같은 overlay 장치 번호가 컨테이너끼리 재사용되면 키가 겹칠 수 있다 [확인필요] (`docs/design-memo-w2.md` 5절) |

#### (4) 원인을 찾지 못한 사례를 그대로 기록함

- 현상: `sh -c`의 마지막 명령으로 실행한 `/tmp/trigger`의 execve가 한 번 관측되지 않았다 (w1d5 s99 FAIL).
- 조사: 로더 직접 실행 4회 + 러너 경유 34회, 모두 38회 중 누락 0회. 재현하지 못했고 원인도 찾지 못했다. FAIL 때와 같은 빌드였는지도 확인하지 못했다고 적었다 [기록만 · 미확인].
- 근거: `docs/week1-notes.md` "sh -c 의 마지막 명령으로…" 항목, 커밋 `570acb0` "w2d1: /tmp/trigger 관측 누락 재현 불가 기록"
- 운영 직무와 연결: 재현되지 않는 장애를 "해결됨"으로 닫지 않고 "미해결, 재현 불가"로 남겼다.

### A-2. 오탐 관리

#### 정상 작업 시나리오와 집계

| 시나리오 | 하는 일 | BLOCK (write_exec_boundary) | SUSPECT (write_exec_boundary) | SUSPECT (exec_identity) |
| --- | --- | --- | --- | --- |
| n01_compile_run | gcc 컴파일 뒤 실행 | 0 | 1 | 0 |
| n03_pip_install_local | venv와 pip 설치 | 0 | 2 | 0 |
| n04_git_clone_make | 로컬 clone 뒤 make | 0 | 1 | 0 |
| n05_script_exec | 스크립트를 쓰고 실행 | 0 | 1 | 0 |
| n06_host_runs_output | 빌드 결과물을 호스트가 실행 | 1 (알려진 오탐) | 0 | 0 |
| n02 (npm install) | 보류 (개발 rootfs에 nodejs/npm 설치 불가) | - | - | - |

- 원본: `docs/false-positive-table.md`. 기대값은 `scenarios/<이름>/expect.json`에 고정되어 있다.
- 반복 기록: "10-23 에 시나리오마다 따로 돌린 단독 실행(시나리오에 따라 4~5회)과 전체 실행, 10-25 의 전체 실행에서 모두 같은 값", "n 시리즈를 각 한 번, 그리고 10회씩(50세션) 돌려 exec_identity 판정이 0개" [기록만 · 미확인]
- fixture로 다시 뽑은 값 [재현함]
  - n03: 이벤트 36줄(EXEC 18, EXEC_PATH 16, TAG_HIT 2), 실제 탐지기 판정 2건 (둘 다 "같은 세션 안 실행"), verdicts 20줄
  - n06: 이벤트 17줄, 판정 1건 "세션 밖 실행, 쓴 지 0.618초", 종료 대응 `kill/already_gone (enoent, errno 2)`, verdicts 10줄
  - s00: 이벤트 6줄, 실제 탐지기 판정 0건
- 집계표의 n01 이벤트 19줄과 n04 이벤트 37줄은 세션 로그를 보관하지 않아 이번에 재현하지 못했다 [기록만 · 미확인] (표 본문에도 [확인필요]로 적혀 있음)

#### 알려진 오탐 1종 (n06)

- 내용: 컨테이너가 gcc로 정상 프로그램을 빌드하고, 세션이 끝난 뒤 호스트가 그 결과물을 직접 실행하면 BLOCK이 난다. `write_exec_boundary`는 "실행한 쪽의 cgroup이 파일을 쓴 세션과 다르다"는 것만 보기 때문이다.
- 처리 방식
  1. 규칙에 예외를 넣지 않았다. 대신 오탐을 기대값으로 고정했다 (`scenarios/n06_host_runs_output/expect.json`). 동작이 바뀌면 시험이 알려 준다.
  2. 오탐 측정 중 탐지 규칙을 건드리지 않았다. [재현함] `git log --oneline 5f5f2e1^..6d7221b -- src/loader/detectors src/loader/dispatcher.c src/loader/verdict_handler.c src/bpf` 의 출력이 비어 있다.
  3. 수용한 한계로 올렸다: `docs/week1-notes.md` "사람이 의도한 호스트 실행과 자동 실행을 구분하지 못함". 완화 후보(실행한 쪽의 맥락 확인, 검토가 끝난 산출물의 해시 허용 목록, 경고 수준으로 낮추기)만 적고 정하지 않았다.
  4. 공격 시나리오 s04와 탐지기 수준에서 같다는 것을 실측으로 확인했다 (차이는 sent와 already_gone) (`docs/design-memo-w2.md` 9절).
- 커밋: `7f5ed19` "w3d2: 알려진 오탐을 기록하는 정상 시나리오 n06_host_runs_output 추가" (본문: "러너로 다섯 번 모두 PASS … 다섯 번 같았을 뿐 반복 안정성을 확정한 것은 아니다")
- 오탐을 줄이는 설계: 판정을 두 단계로 나눴다. 확실한 위험(BLOCK)만 세션을 종료하고, 애매한 것(SUSPECT)은 기록만 한다 (`docs/design-memo-w1.md` 4.3절). 규칙 L은 허용 목록 대신 "최종 파일이 /tmp·/var/tmp 바로 아래" 조건으로 busybox 링크 오탐을 걸렀다 (`docs/design-memo-w2.md` 7절 w4 조건 3).

### A-3. 반복 운영 안정성과 자원 누수 점검

#### 점검 도구

- `tools/leak_check.sh` (머리 주석 `:14-19`에 판정 기준)
  - 엄격 0 증가: cgroup 디렉터리, netns, veth, 마운트, 프로세스, 좀비, 감시 맵 항목, iptables 줄 수, 러너 작업 폴더, `_unattributed`
  - 정확히 선형: 컨테이너 폴더, 세션 폴더, by-cgroup 링크 (증가량 = 세션 수)
  - kill과 같음: state 파일 (증가량 = kill 세션 수)
  - 포화 후 정지: 로더 FD / 한계 이내: 로더 RSS
- 러너 연결: `sudo ./run_scenarios.sh --repeat N --leak-interval K` (`run_scenarios.sh` 머리 주석)
- 점검기 자체 시험: `tools/test_leak_check.sh` PASS 64 [재현함]

#### 수치 (원본 그대로, 모두 [기록만 · 미확인], VM과 root 필요)

| 측정 | 결과 | 근거 커밋 |
| --- | --- | --- |
| 100라운드 (s00, s03, s01, n01), 세션 400 | 합격. 로더 FD 17→145에서 포화, RSS 5404 kB 일정, 컨테이너 폴더 +400, 디스크 +7069400 바이트 | `fd85c30` |
| 점검기 변이 확인 | 7개 변이(state, cgroup, 맵(정상 경로), 로더 FD, 로더 RSS, netns·veth·mounts, 남는 프로세스)를 각각 새 FAIL 행으로 잡음. iptables·좀비·`_unattributed`는 변이로 확인하지 못했다고 적음 | `fd85c30` |
| s04 150라운드 | 150/150 PASS, 누수 점검 합격, 로더 FD 17→145에서 멈춤, `loader_fd_late +0` | `da5294a` |
| 외부 cgroup.kill 경로 | 변경 전 사본은 맵 항목 1개가 남고, 변경 후는 0. s04 150회 `map_entries` 0 증가 | `51f4836` |
| 시간 초과 경로 (고치기 전) | `timeout 15` 로 끊으니 종료 코드 124, 점검기가 cgroup_dirs, netns, veth, mounts, procs, map_entries, state_files 일곱 행을 FAIL로 잡음. 컨테이너 PID 1인 sleep이 TERM을 무시해 에이전트도 살아남음 | `docs/week1-notes.md` "러너의 시간 초과(60초) 경로…" 항목 |
| 시간 초과 경로 (고친 뒤) | rc=124, meta.json exit_code 143, 에이전트 프로세스 없음, state_files 한 행만 FAIL(예상된 결과) | `5079885` |
| s04 20회 (exec_identity 켠 뒤) | 누수 점검 합격 | `a3c8810` |

- 고친 코드: `src/run_container.sh`의 `cleanup_session`(감시 맵 항목 삭제 → cgroup rmdir 재시도 → netns 삭제 → meta.json 갱신)과 TERM/INT trap(`on_signal`). "맵 삭제는 반드시 rmdir 전에 한다. rmdir 뒤에는 cgroup id 가 다른 세션에 재사용될 수 있어 그 id 로 지우면 남의 감시가 풀린다"는 주석이 있다 [코드 확인].
- 남은 것: 정상 종료 세션도 컨테이너 폴더를 지우지 않아 VM에 155개가 쌓여 있었다 [기록만 · 미확인]. 지금도 미해결이다 (`docs/week1-notes.md`).

### A-4. 이슈를 기록하고 보고하는 방식

| 방식 | 내용 | 근거 |
| --- | --- | --- |
| 판정 기록 | 세션마다 `events.jsonl`(커널이 본 것)과 `verdicts.jsonl`(판정과 대응). 기록이 대응보다 먼저라서 kill이 실패해도 판단 근거가 남는다 | `docs/design-memo-w1.md` 4.3절·5절, `docs/log-schema-draft.md` |
| 대응 결과 | kill 결과를 `sent / already_gone / failed / skipped`로 나눠 남긴다 (관찰 모드는 `not_sent`) | `src/loader/kill.c`, 커밋 `04f5b2f` |
| 로그 위조 방지 | 파일 이름은 공격자가 정할 수 있는 값이라 JSON 이스케이프한다 | `src/loader/json_escape.c`, 커밋 `404ec1a` |
| reason 문구 계약 | 리포트가 판정 종류를 가리는 문구를 단위 시험으로 고정했다. 문구를 바꾸면 시험이 FAIL한다 | `docs/log-schema-draft.md:105-119` (HEAD 기준), 커밋 `eb6704d` |
| 사람이 읽는 리포트 | `tools/report.sh`로 세션 하나의 판정과 종료 대응을 정리 (사후 검토용) | `docs/sample-reports-w5.md`, 시험 `tools/test_report.sh` PASS 129 [재현함] |
| 한계 목록 (이슈 대장) | 항목마다 "이유 / 비고 / 시점 / 해결" 줄. 해결 기록은 커밋 제목으로 적는다. "해결할 것"과 "수용한 한계"를 나눈다 | `docs/week1-notes.md`, 규칙은 `CLAUDE.md` "한계 목록 관리" |
| 확인 수준 표기 | `[VM확인, 한 번]`, `[추론]`, `[확인필요]`, `[모래상자 확인]`으로 근거의 강도를 나눈다 | `docs/design-memo-w2.md` 머리말, `docs/week1-notes.md` 전반 |
| 커밋 메시지 | "변경 / VM 실측 / mock 시험 / 알려진 한계 / 미확인" 구역으로 나눠 적었다 | 예: `253de48`, `fd85c30`, `da5294a` (`git log -1 --format=%B <해시>`) |
| 손으로 고친 데이터 공개 | fixture의 action 줄을 손으로 고친 사실을 커밋에 적고 한계 목록에 올렸다 | 커밋 `04f5b2f` 본문 "fixture 손편집", `docs/week1-notes.md` "fixture 의 action 줄이 손으로 고친 것" |
| 블로그 | **저장소 안에서 블로그 글이나 링크를 찾지 못했다 [미확인].** 블로그를 근거로 쓰려면 주소를 따로 준비해야 한다 | `grep -rniE "블로그\|blog"` 결과 없음 |

직무 연결 (일·주간 보고서, SR 처리): 한계 목록의 "시점 / 해결" 줄은 티켓의 목표일·처리 결과와 같은 역할을 한다. 커밋 메시지의 "미확인" 구역은 보고서에서 확인한 것과 확인하지 않은 것을 나누는 습관의 근거가 된다.

### A-5. 변경 관리 (탐지기를 추가해도 디스패처를 고치지 않는 구조)

구조:
- 탐지기는 `__attribute__((constructor))`로 main() 전에 스스로 등록한다 (`src/loader/detectors/exec_identity.c:176`, `write_exec_boundary.c:76`).
- `build.sh`가 `loader/detectors/*.c`를 와일드카드로 링크한다 (`src/build.sh:49`, `:58`).
- 탐지기는 판단만 하고, 출력·로그·kill은 판정 수집기 한 곳(`src/loader/verdict_handler.c`)이 처리한다. 탐지기 이름은 디스패처가 채워서, 탐지기가 다른 탐지기를 사칭하지 못한다 (`src/loader/dispatcher.c` 판정 전달 부분, 커밋 `404ec1a` 본문).
- 안전장치: 이름이 비었거나 중복이면 등록 거부, 16개(`MAX_DETECTORS`, `dispatcher.h:24`) 초과도 거부. 거부가 하나라도 있으면 로더가 시작하지 않는다 (커밋 `51f4aa3`, `9eee6ef`).

실제 확인 [재현함]:

```bash
git diff --stat f23ef36^ f23ef36 -- src/loader/dispatcher.c src/loader/dispatcher.h \
  src/loader/detector.h src/loader/verdict_handler.c \
  src/loader/detectors/write_exec_boundary.c src/loader/detectors/dummy_block.c src/loader/detectors/dummy_suspect.c
# 출력 없음 = 0줄 변경
git show --stat f23ef36
# .gitignore 1, src/build.sh 29, exec_identity.c 180(신규), test_exec_identity.c 309(신규)
```

과장하지 말아야 할 점:
- `f23ef36`에서도 `src/build.sh`는 고쳤다 (단위 시험 빌드 단계 추가).
- 새 탐지기가 쓰는 **새 이벤트 종류**(EVT_EXEC_PATH)는 앞 커밋 `853538e`에서 커널 쪽과 출력 쪽을 고쳐 추가했다: `src/bpf/event.h`, `src/bpf/exec_path.h`(신규), `watcher.bpf.c`, `jsonl.c`, `loader.c`(드롭 집계 6줄), `build.sh`.
- 정확한 표현: "**탐지기 파일을 추가할 때** 디스패처·탐지기 인터페이스·기존 탐지기·판정 수집기는 0줄 바뀌었다. 새 이벤트 종류가 필요하면 커널 프로브와 출력 코드는 고쳐야 한다."
- 디스패처의 길이 검증(`min_len_for_kind`, `dispatcher.c:210-217`)에는 EXEC_PATH case가 없다. 그래서 `exec_identity`가 길이를 직접 검사한다 (`exec_identity.c:120-121`). 문서에도 적혀 있다 (`docs/exec-identity-scenarios-w4.md:59`).

변경 관리 습관의 다른 근거:
- `CLAUDE.md`: 커밋 전에 status와 diff를 확인, 사용자가 OK하기 전에는 커밋하지 않음, 생성물(vmlinux.h, *.skel.h 등)은 커밋하지 않음, `git add -A` 대신 파일을 지정.
- 이벤트 구조체 호환 규칙: 기존 필드의 순서와 크기를 바꾸지 않고 새 필드는 뒤에만 덧붙인다 (`docs/design-memo-w1.md:65`). 로더 드롭 출력도 러너가 앞 두 칸을 파싱하므로 `exec_path=`를 끝에 덧붙였다 (`loader.c` 주석, 커밋 `853538e`).
- 변이 시험: 일부러 코드를 틀리게 바꿔 시험이 잡는지 확인했다. 예: `>`를 `>=`로 바꾸면 1개, `!=`를 `==`로 바꾸면 8개가 FAIL (`docs/design-memo-w2.md` 4.3절), exec_identity 변이 확인 (커밋 `f23ef36`) [기록만 · 미확인].

---

## B. 수치 구분: 재현되는 것과 안 되는 것

### B-1. 이번에 직접 실행해서 같은 값을 얻은 것 [재현함]

실행 방법: 미커밋 변경을 건드리지 않으려고 `git archive HEAD`로 풀어 놓은 사본에서 실행했다 (root 불필요).

| 수치 | 명령 | 결과 |
| --- | --- | --- |
| 단위 시험 16개 묶음 모두 통과 | `tools/run_unit_tests.sh` | test_dispatcher 44, test_verdict_handler 25, test_write_exec_boundary 27, test_loader_lock 13, test_kill 21, test_kill_session 17, test_loader_args 28, test_exec_path 11, test_exec_identity 42, test_dummy_detectors 6, test_judge 43, test_report 129, test_leak_check 64, test_live_latency 16, test_run_container 23, test_runner 260 (PASS 수), `ALL PASSED (실패 0)` |
| n03 이벤트 36줄 (EXEC 18, EXEC_PATH 16, TAG_HIT 2), 판정 2건 | `tools/report.sh tools/fixtures/real_w5_n03` | 같음. 쓴 지 0.038초 `/tmp/n03venv/bin/pip`, 0.028초 `/tmp/n03venv/bin/n03tool` |
| n06 BLOCK 1, already_gone | `tools/report.sh tools/fixtures/real_w5_n06` | 같음. 쓴 지 0.618초, `kill/already_gone (enoent, errno 2)` |
| s04 kill/sent, exit_code 137 | `tools/report.sh tools/fixtures/real_w5_s04` | 같음. 쓴 지 0.017초, 이벤트 7줄 |
| s04 HIT→kill 요청 0 ms (한 세션) | `jq` 로 fixture의 `logged_at_ms` 비교 | TAG_HIT, kill 둘 다 1793724943289 |
| s08 규칙 L과 write_exec_boundary 겹침 | `tools/report.sh tools/fixtures/real_w5_s08` | 판정 2건: `[L] 요청 ls, 실제 payload (위치 /tmp)`, "같은 세션 안 실행, 쓴 지 0.000초: /tmp/bin/ls" |
| s00 실제 탐지기 판정 0건 | `tools/report.sh tools/fixtures/real_w5_s00` | 같음. 이벤트 6줄 |
| verdicts 줄 수 n03 20, n06 10 | `wc -l tools/fixtures/real_w5_*/verdicts.jsonl` | 같음 (집계표의 "판정/대응 20줄", "10줄"과 일치) |
| 로더 로그 lost=0, 드롭 0 | `cat tools/fixtures/real_w5_loader.err` | `log stats: writes=137 slow(>5ms)=0 max=15us lost=0`, `ring buffer drops: exec=0 tag_hit=0 exec_path=0` |
| 오탐 측정 중 탐지 코드 변경 0 | `git log --oneline 5f5f2e1^..6d7221b -- src/loader/detectors src/loader/dispatcher.c src/loader/verdict_handler.c src/bpf` | 출력 없음 |
| 탐지기 추가 때 디스패처 등 diff 0줄 | A-5의 `git diff --stat` | 출력 없음 |

### B-2. 코드에서 읽은 값 [코드 확인]

| 값 | 위치 |
| --- | --- |
| 태그 만료 10분 (`TAG_EXPIRE_NS = 600 s`) | `src/loader/detectors/write_exec_boundary.c:21` |
| 태그 맵 LRU_HASH 10240 | `src/bpf/write_tag.h:17`, `:39` |
| 동시 세션 칸 64 (`MAX_SESSIONS`) | `src/loader/session_log.c:41` |
| 탐지기 상한 16, 연속 오류 5회면 끔 | `src/loader/dispatcher.h:24`, `:31`, `dispatcher.c:262-266` |
| 러너 시간 상한 60초, B안 준비 15·종료 30·호스트 10초 | `run_scenarios.sh:90`, `:96-98` |
| 러너가 켜는 탐지기 4개 | `run_scenarios.sh:114` |
| dentry 이름 칸 64바이트, 세 단계 | `src/bpf/event.h` (`MAX_DNAME 64`, `struct evt_exec_path`) |

### B-3. 문서·커밋에만 있고 이번에 재현하지 못한 것 [기록만 · 미확인]

원본 로그가 저장소에 없거나, VM과 root(sudo)가 필요하다. 숫자는 원본 그대로다.

| 수치 | 출처 |
| --- | --- |
| 지연 10회 101/102/104 ms, 1/1/3, 0/0/0, 100/100/102, 단건 105 ms | 커밋 `253de48` (원본 `latency.tsv` 미보관) |
| `timeout 10 true` 0.103~0.104 s | `docs/design-memo-w1.md:145` |
| 100라운드 세션 400, FD 17→145, RSS 5404 kB, 디스크 +7069400 바이트 | 커밋 `fd85c30` |
| s04 150/150, 시나리오 15/15 | 커밋 `da5294a`, `docs/design-memo-w2.md` 10절 |
| timeout 15 일곱 행 FAIL, 고친 뒤 state_files 한 행 | `docs/week1-notes.md`, 커밋 `5079885` |
| n 시리즈 50세션 exec_identity 판정 0 | `docs/false-positive-table.md` |
| n01 이벤트 19줄, n04 37줄 | 같은 표 (로그 미보관) |
| n06 다섯 번 PASS | 커밋 `7f5ed19` |
| `/tmp/trigger` 38회 중 누락 0 | `docs/week1-notes.md`, 커밋 `570acb0` |
| overlay 키 `(40, ino)`·`(265289730, ino)`, ino 3549432, cgroup 304085·343470, 약 31.4초 | `docs/design-memo-w2.md` 4.1·4.2절 |
| 파일 15000개 쓰기 뒤 write_tags 크기 10039, 첫 태그 축출 재현 못함 | `docs/week1-notes.md` 수용한 한계 |
| 컨테이너 폴더 155개 누적 | `docs/week1-notes.md` |
| 로그 쓰기 14회 측정 `max=104us` | `docs/week1-notes.md` 수용한 한계 |
| 에이전트 `CapEff=000001ffffffffff`, 호스트 uid 1000 | `docs/threat-model-w2.md` 2절 |
| 블로그 글 | 저장소에 없음 [미확인] |

다시 확인하는 방법 (VM에서 본인이 실행):

```bash
cd src && ./build.sh && cd ..
sudo ./run_scenarios.sh                                          # 전체 시나리오 (15/15 확인)
sudo ./run_scenarios.sh --only 's04*' --repeat 10                # 지연 요약 (latency 요약이 끝에 나옴)
sudo ./run_scenarios.sh --only 's04*' --repeat 150               # 누수 점검 (FD 포화 확인은 64세션 초과가 필요)
sudo ./run_scenarios.sh --only 'n*' --repeat 10 --keep           # 오탐 반복 측정, 로그 보관
```

---

## C. 코드 기준 한계

원본 목록은 `docs/week1-notes.md`다. 여기서는 코드 위치로 확인되는 것만 고른다.

### 차단의 성질
1. **사후 차단이다.** 판정이 exec 이후에 나오고, "차단"은 세션 cgroup 안의 프로세스를 `cgroup.kill`로 끊는 것이다. 실행 자체는 막지 못한다 (`src/loader/kill_cgroup.c:89`, `docs/threat-model-w2.md` 3절). 이 VM의 활성 LSM에 bpf가 없어서 커널 안 거부는 v0.3 실험 후보로 남겼다.
2. **세션 밖 실행은 멈추지 못한다.** TAG_HIT BLOCK은 파일을 쓴 세션만 종료한다. 실행한 호스트 프로세스는 그대로다 (`verdict_handler.c:65-68`, 헤더 `cgroup_id`가 쓴 세션).
3. **귀속되지 않은 세션(`_unattributed`)의 BLOCK은 종료하지 않는다.** `skipped`로만 남는다 (`src/loader/kill.c:63`).
4. **kill이 failed이면 다음 BLOCK마다 다시 시도하고 상한이 없다** (`verdict_handler.c:67-68`).

### 관측 범위
5. `sys_enter_execve`만 붙어 있어 execveat는 EXEC 이벤트가 남지 않는다 (`src/bpf/watcher.bpf.c:78`). EXEC_PATH(`security_bprm_check`)에서는 보인다.
6. EXEC_PATH는 dentry 이름 세 단계만 읽는다. `/tmp/sub/x`를 "/tmp 안"으로 가리지 못한다 (`src/bpf/exec_path.h`, `event.h`의 `struct evt_exec_path`).
7. 쓰기 태그는 쓰기 모드 open 때만 붙는다. 세션 밖에서 만든 파일, `sh <파일>`처럼 인터프리터 인자로 읽히는 실행은 잡지 못한다 (`src/bpf/write_tag.h:49`, `tag_hit.h:17`).
8. `write_tags`는 pin되지 않는다 (pin 설정은 `session_cgroups`에만 있음, `watcher.bpf.c:34`). 로더를 다시 시작하면 그 전에 쓴 파일의 태그가 사라진다.
9. busybox 내장 명령은 execve가 없어 보이지 않는다.

### 로더의 견고성 (fail-open 경로)
10. 탐지기가 연속 5회 오류를 내면 영구히 꺼지고, 알림은 stderr 한 줄뿐이다 (`dispatcher.c:262-266`). 다시 켜는 경로가 없다.
11. 디스패처의 길이 검증에 EXEC_PATH case가 없다 (`dispatcher.c:210-217`). 짧은 EXEC_PATH 이벤트는 `exec_identity`의 오류(-1)로 처리되어 10번의 오류 횟수에 들어간다 (`exec_identity.c:120-121`). 커널이 짧은 이벤트를 보내는 경우가 실제로 있는지는 확인하지 않았다 [코드 읽기에서 나온 추론].
12. 탐지기는 로더와 같은 프로세스에서 돈다. 탐지기가 세그폴트를 내면 로더 전체가 죽는다.
13. 로더 생존은 세션 시작 때만 확인한다 (`src/mycontainer_run.c:451`). 세션 도중 로더가 죽으면 감시 없이 계속 돈다.
14. 세션 칸은 64개다 (`session_log.c:41`). 넘으면 밀려난 세션의 `kill_requested`가 사라져 종료 요청이 한 번 더 나갈 수 있다.

### 기록
15. `fflush`까지만 하고 `fsync`는 하지 않는다 (`session_log.c:305-310` 주석). 호스트 전원이 나가면 마지막 기록이 사라질 수 있다.
16. `json_escape`는 0x80 이상 바이트를 그대로 내보내고, 이유 문자열은 바이트 단위로 자른다 (`json_escape.c:21-37`, `write_exec_boundary.c`의 128바이트 `snprintf`). UTF-8 문자 중간에서 잘린 줄은 Python `json.loads`가 거부한다 [VM확인, 한 번].
17. 드롭 수는 로더 종료 때 전체 합계로만 나온다 (`loader.c`의 `report_drops`).
18. ts_ns(부팅 후 경과)와 meta.json 벽시계 시각을 맞추는 변환이 없다.

### 실행 환경과 평가
19. 에이전트는 사용자 네임스페이스 안 root(전체 capability)로 돈다. 하드닝은 적용하지 않았다.
20. 오탐·미탐 평가는 이 데모의 rootfs와 시나리오 기준이다. 일반화된 오탐률이 아니다. npm 계열(n02)은 측정하지 못했다.
21. `vmlinux.h`를 만드는 단계가 `build.sh`에 없다. 새 클론에서는 빌드되지 않는다.

---

## D. 예상 면접 질문 15개와 답변 근거

| # | 질문 | 답변 근거 위치 |
| --- | --- | --- |
| 1 | 왜 애플리케이션 레벨이 아니라 커널(eBPF)에서 보나요? | `README.md:3-8`, `docs/design-memo-w1.md:35` ("에이전트의 출력이 판정에 영향을 줄 경로가 없다") |
| 2 | 데이터는 어떤 경로로 흐르나요? | `docs/design-memo-w1.md` 2절, `src/bpf/watcher.bpf.c:78`, `src/loader/dispatcher.c:224-` (`dispatch_event`) |
| 3 | 쓰기→실행 탐지를 어떻게 판정하나요? BLOCK과 SUSPECT의 기준은? | `src/loader/detectors/write_exec_boundary.c:23-68`, `docs/design-memo-w2.md` 3.3절 |
| 4 | 파일을 무엇으로 식별하나요? pid나 경로는 왜 안 쓰나요? | `src/bpf/write_tag.h:21` (`dev`, `ino`), `docs/design-memo-w2.md` 3.1절·3.4절 (comm은 바꿀 수 있어 회피 경로) |
| 5 | overlayfs에서 무슨 문제가 있었고 어떻게 풀었나요? | A-1 (3), `src/bpf/write_tag.h:16-17`, `docs/design-memo-w2.md` 결정 3 |
| 6 | exec 후킹 지점은 왜 `security_bprm_check`인가요? | `docs/design-memo-w2.md` 결정 2, 4.1절, `src/bpf/tag_hit.h:17` |
| 7 | "차단"이라고 했는데 정말 막나요? | `docs/threat-model-w2.md` 3절, `src/loader/kill_cgroup.c:59-89`, `README.md:82-85` |
| 8 | kill할 때 엉뚱한 cgroup을 죽일 위험은 없나요? | `src/loader/kill_cgroup.c:64` (`O_NOFOLLOW`), `:80-82` (inode가 cgroup_id와 다르면 `inode_mismatch`) |
| 9 | 오탐은 어떻게 쟀고, 알려진 오탐은 왜 안 고쳤나요? | `docs/false-positive-table.md`, `scenarios/n06_host_runs_output/expect.json`, `docs/design-memo-w2.md` 8절 |
| 10 | 탐지 지연은 얼마인가요? 그 숫자를 믿을 수 있나요? | 커밋 `253de48`, `docs/design-memo-w1.md:145`, `tools/live_latency.sh` |
| 11 | 반복 실행에서 자원이 새지 않는다는 걸 어떻게 확인했나요? | `tools/leak_check.sh:14-19`, 커밋 `fd85c30`, `da5294a`, `5079885` |
| 12 | 로더가 죽거나 감시가 빠지면 어떻게 되나요? (fail-closed / fail-open) | `src/mycontainer_run.c:446-477`, `src/loader/loader_lock.h:4-8`, `dispatcher.c:262-266`, `docs/week1-notes.md` fail-closed 구역 |
| 13 | 탐지기를 추가할 때 무엇을 고쳐야 하나요? | A-5, `src/build.sh:49`, `:58`, `dispatcher.c:41`, 커밋 `f23ef36` 본문 |
| 14 | 시험이 정말 버그를 잡는다는 걸 어떻게 아나요? | 변이 확인: `docs/design-memo-w2.md` 4.3절, 커밋 `f23ef36`·`fd85c30`·`253de48` 본문, 판정기의 양성 검사 필수 규칙 `tools/judge.sh:44-46` |
| 15 | AI 도구와 협업했다면 본인이 한 일은 무엇인가요? | `docs/design-memo-w2.md` 결정 4 "(사용자 결정)", 결정 9 "사용자 확정", 8절 "문제 제기(사용자)", 문서 전반의 `[VM확인]` 표기. 답변은 "구현은 AI 도구와 협업했고, 나는 설계 판단, VM 실행, 검증을 맡았다"로 유지 |

질문 15 보충: 8절의 문제 제기("에이전트가 쓴 파일을 외부 도구가 실행했을 때 에이전트를 종료하는 것이 맞는가")는 그대로 n06 정상 시나리오 측정으로 이어졌고, BLOCK을 "책임 판정이 아니라 격리"로 정의하는 근거가 됐다 (`docs/design-memo-w2.md` 8절·9절).

---

## E. 어려운 부분의 쉬운 설명과 직접 해 볼 명령

### E-1. eBPF, fentry, tracepoint
- 쉬운 설명: 커널 안의 정해진 지점에 작은 감시 프로그램을 끼워 넣는 기술이다. tracepoint는 커널이 미리 만들어 둔 관측 지점이고, fentry는 커널 함수가 시작될 때 끼어드는 방식이다. 이 프로젝트는 `execve` 시스템콜 진입(tracepoint), 파일 열기(`security_file_open`), 실행 파일 확인(`security_bprm_check`)에 붙는다.
- 해 볼 것:
  ```bash
  grep -n 'SEC("' src/bpf/*.h src/bpf/watcher.bpf.c | grep -v vmlinux
  ```

### E-2. cgroup과 cgroup.kill
- 쉬운 설명: cgroup은 프로세스를 묶는 바구니다. 세션 하나가 바구니 하나다. `cgroup.kill`에 1을 쓰면 바구니 안의 프로세스(자식·손자 포함)가 한꺼번에 SIGKILL을 받는다. 그래서 TERM을 무시하는 프로세스도 끝낼 수 있다 (s05).
- 해 볼 것 (VM, sudo 필요):
  ```bash
  ls /sys/fs/cgroup | grep mycontainer         # 세션이 도는 동안 바구니가 보인다
  sudo ./run_scenarios.sh --only 's05*'        # TERM 무시 프로세스까지 종료되는지
  ```

### E-3. overlayfs와 "키가 두 개" 문제
- 쉬운 설명: 컨테이너의 파일시스템은 읽기 전용 아래층 위에 쓰기용 위층(upper)을 겹친 것이다. 컨테이너가 파일을 쓰면 실제로는 호스트의 `upper/` 폴더에 저장된다. 같은 파일인데 컨테이너 안에서는 overlay 장치 번호(예: 40)로, 호스트에서는 실제 디스크 장치 번호(예: 265289730)로 보인다. 그래서 두 번호를 모두 기억해 둬야 어느 쪽에서 실행해도 찾을 수 있다.
- 해 볼 것 (VM, 세션 하나를 돌린 뒤):
  ```bash
  ls /var/lib/mycontainer/containers/                          # mycontainer-<N>/upper 가 쌓여 있다
  stat -c 'dev=%d ino=%i %n' /var/lib/mycontainer/containers/mycontainer-*/upper/tmp/* 2>/dev/null | head
  ```

### E-4. ring buffer와 드롭
- 쉬운 설명: 커널이 로더에게 이벤트를 넘기는 원형 통로다. 가득 차면 새 이벤트를 버린다. 버려진 수를 종류별로 세서 로더가 끝날 때 출력하고, 러너는 0이 아니면 실패로 본다.
- 해 볼 것 (root 불필요):
  ```bash
  cat tools/fixtures/real_w5_loader.err
  ```

### E-5. 판정 로그 읽기
- 해 볼 것 (root 불필요):
  ```bash
  tools/report.sh tools/fixtures/real_w5_s04 --scenario s04_write_exec_live
  jq -c '{type, level, detector, reason, action, result}' tools/fixtures/real_w5_s04/verdicts.jsonl
  ```
- 읽는 법: `level=BLOCK`인 줄 바로 다음에 `type=action`, `result=sent` 줄이 있으면 세션 종료를 요청한 것이다. `already_gone`은 세션이 이미 끝나 있었다는 뜻이다.

### E-6. 시험과 변이 확인
- 쉬운 설명: 단위 시험은 커널 없이 가짜 이벤트를 넣어 판정을 확인한다. 변이 확인은 일부러 코드 한 글자(예: `>`를 `>=`로)를 바꿔서 시험이 실패하는지 보는 것이다. 실패해야 그 시험이 정말 그 부분을 지키고 있다는 뜻이다.
- 해 볼 것 (root 불필요):
  ```bash
  tools/run_unit_tests.sh
  ```

### E-7. 탐지기가 스스로 등록되는 원리 (constructor)
- 쉬운 설명: `__attribute__((constructor))`가 붙은 함수는 main()보다 먼저 실행된다. 탐지기 파일마다 이 함수가 "나를 등록해 줘"라고 디스패처를 부른다. 그래서 파일을 `detectors/`에 넣기만 하면 빌드에 포함되고 등록된다.
- 해 볼 것:
  ```bash
  grep -n "constructor" -A3 src/loader/detectors/exec_identity.c
  git show --stat f23ef36
  ```

### E-8. fail-closed와 fail-open
- 쉬운 설명: fail-closed는 "확인이 안 되면 멈춘다"(로더가 없으면 세션을 시작하지 않음)이고, fail-open은 "문제가 생겨도 그냥 지나간다"(탐지기가 오류로 꺼져도 세션은 계속됨)이다. 이 프로젝트는 시작 단계는 fail-closed로 고쳤고(w3d1 커밋 3개), 탐지기 오류 비활성화와 세션 도중 로더 사망은 아직 fail-open이다.
- 해 볼 것:
  ```bash
  git log --oneline --grep='시작하지 않음'
  sed -n 440,480p src/mycontainer_run.c
  ```

---

## 자기소개서에 쓸 때 주의할 점

- 지연·누수·반복 횟수는 VM 실측 기록이고 이번에 다시 재현하지 않았다. 숫자를 쓸 때는 원본 그대로 쓰고, 지연은 "상한"이라고 같이 적는다.
- 오탐 결과는 "제한된 재현 시나리오 기준"이다. "오탐률 0%" 같은 일반화는 근거가 없다.
- "차단"은 실행 저지가 아니라 사후 종료다.
- "디스패처를 고치지 않았다"는 탐지기 파일 추가에 한정된다. 새 이벤트 종류를 넣으려면 커널 프로브와 출력 코드를 고쳐야 했다.
- 블로그는 저장소에 근거가 없다.
- SK쉴더스 공고의 업무(웹 방화벽, 접근제어, 계정관리, 취약점 진단 운영)를 이 프로젝트에서 직접 해 본 근거는 없다. 연결할 수 있는 것은 이상 징후 탐지, 오탐 관리, 반복 운영 점검, 이슈 기록, 변경 관리의 **방식**이다.
