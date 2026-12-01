# Agent Runtime Security Monitor

**AI 코딩 에이전트가 셸에서 한 일을 에이전트 바깥, 리눅스 커널(eBPF)에서 지켜보고, 위험하면 세션을 끊는 런타임 감시 도구**

![Linux](https://img.shields.io/badge/Linux-BTF%20%2B%20cgroup%20v2-informational)
![eBPF](https://img.shields.io/badge/eBPF-fentry%20%7C%20tracepoint-orange)
![C](https://img.shields.io/badge/C-libbpf%20CO--RE-blue)
![Scenarios](https://img.shields.io/badge/scenarios-150%2F150%20passed-brightgreen)
![Status](https://img.shields.io/badge/status-v0.1%20learning%20demo-lightgrey)

<!--
[이미지 요청 #1] 데모 GIF 또는 스크린샷 (이 주석 자리에 넣기)
  - 무엇: 터미널 2개를 나란히. 왼쪽은 `sudo ./myc_loader` 실행 화면, 오른쪽은 s04 처럼 세션이 쓴 파일을 호스트가 실행하는 장면.
  - 보여 줄 것: 왼쪽에 BLOCK 판정과 kill/sent 줄이 찍히고, 오른쪽 세션이 137 로 끝나는 순간.
  - 권장 형식: GIF (10~15초) 또는 PNG 1장, 가로 1200px 안팎. 저장 위치 제안: docs/images/demo.gif
-->

> **학습 목적의 데모이며 프로덕션 보안 제품이 아닙니다.**
> 새로운 공격 기법을 제안하는 연구가 아니라, 이미 공개되고 패치된 우회 패턴을 학습해 방어 시스템을 직접 구현해 본 엔지니어링 프로젝트입니다.
> Falco, Tetragon 같은 성숙한 도구가 이미 있습니다. 직접 만든 이유는 동작 원리를 이해하고, 이벤트를 시간 순으로 엮는 상관 탐지를 자유롭게 설계해 보기 위해서입니다.

## 목차

- [왜 만들었나](#왜-만들었나)
- [무엇을 하나](#무엇을-하나)
- [동작 방식](#동작-방식)
- [탐지 규칙](#탐지-규칙)
- [실제 출력 예시](#실제-출력-예시)
- [빠른 시작](#빠른-시작)
- [검증 결과](#검증-결과)
- [한계](#한계)
- [프로젝트 구조](#프로젝트-구조)
- [로드맵](#로드맵)
- [문서](#문서)
- [개발 방식](#개발-방식)

## 왜 만들었나

AI 코딩 에이전트에게 셸 실행 권한을 주면, 에이전트는 파일을 쓰고 프로그램을 실행합니다. 이를 막는 안전장치는 보통 에이전트 안(명령 허용 목록, 프롬프트 규칙 등)에 있습니다. 하지만 애플리케이션 레벨의 장치는 구조적으로 우회될 수 있습니다.

- 허용된 명령으로 스크립트를 **쓰고**, 그 스크립트를 나중에 **실행**한다
- 에이전트가 만든 결과물을 **사람이나 호스트가 실행**하게 만든다
- 디스크에 파일을 남기지 않고 **메모리(memfd)에서 실행**한다
- 실행 파일을 **익숙한 이름의 링크로 위장**한다

이 프로젝트는 이런 행동을 에이전트가 손댈 수 없는 위치, 즉 호스트 커널에서 관측합니다. 개별 명령이 아니라 "쓰고 나서 실행한다" 같은 행동의 연결로 판정합니다.

## 무엇을 하나

| 기능 | 설명 |
| --- | --- |
| 세션 격리 실행 | 에이전트를 컨테이너 세션(사용자 네임스페이스, cgroup, netns, overlay rootfs) 안에서 실행합니다 |
| 커널 관측 | eBPF 프로그램 4개가 세션의 `execve`, 쓰기 open, 실행 직전 검사(`security_bprm_check`)를 관측합니다 |
| 행동 기반 탐지 | 탐지기 2종이 이벤트를 판정합니다: 쓰기→실행 경계(`write_exec_boundary`), 실행 정체성(`exec_identity`) |
| 세션 종료 (kill switch) | BLOCK 판정이면 세션 cgroup 을 `cgroup.kill` 로 끊어 후속 행동을 멈춥니다 |
| 세션별 기록 | 이벤트, 판정, 대응을 세션 폴더에 JSONL 로 남깁니다 ([로그 스키마](docs/log-schema.md)) |
| 세션 리포트 | `tools/report.sh` 가 세션 폴더 하나를 사람이 읽는 판정 목록으로 정리합니다 |
| 회귀 시험 | 시나리오 15개를 실제 로더와 컨테이너로 돌려 PASS/FAIL 을 냅니다. 자원 누수 점검과 지연 측정 포함 |
| 관찰 모드 | `--no-kill`: BLOCK 을 기록만 하고 세션은 끊지 않습니다 (오탐 측정용) |

## 동작 방식

```mermaid
flowchart LR
    subgraph S["세션 (컨테이너)"]
        A["AI 에이전트<br/>셸 명령 실행"]
    end
    H["호스트 프로세스"]

    subgraph K["호스트 커널 (eBPF)"]
        P["프로그램 4개<br/>execve · 쓰기 open · bprm_check"]
        M[("맵<br/>session_cgroups · write_tags")]
        R[("events 링버퍼")]
    end

    subgraph U["로더 (userspace)"]
        D["디스패처 → 탐지기"]
        V["판정 처리<br/>SUSPECT · BLOCK"]
    end

    L[("세션 폴더<br/>events / verdicts / meta")]

    A -->|exec, 파일 쓰기| P
    H -->|exec| P
    P <-->|세션 확인, 쓰기 태그| M
    P -->|이벤트| R
    R --> D --> V
    V -->|기록| L
    V -->|BLOCK: cgroup.kill| S
```

1. **세션 시작**: `run_container.sh` 와 `mycontainer_run` 이 컨테이너를 만들고, 세션 cgroup id 를 pin 된 BPF 맵 `session_cgroups` 에 등록합니다. 로더가 떠 있지 않으면 세션을 시작하지 않습니다 (fail-closed).
2. **관측**: eBPF 프로그램은 호스트 커널의 훅에 붙어 있어 모든 프로세스가 지나갑니다. 프로그램이 cgroup 으로 세션 것만 골라 이벤트로 올립니다. 세션이 쓴 파일은 (dev, inode) 로 `write_tags` 에 태그해 두고, 누가 실행하든(호스트 포함) 태그를 찾아 `TAG_HIT` 를 냅니다.
3. **판정**: 로더가 링버퍼에서 이벤트를 꺼내 디스패처로 탐지기에 나눠 줍니다. 탐지기는 파일 하나로 추가할 수 있습니다.
4. **대응**: BLOCK 이면 세션 cgroup 에 `cgroup.kill` 을 써서 세션 안 프로세스를 모두 끊고, 결과(`sent` / `already_gone` / `failed` / `skipped`)를 기록합니다.

<!--
[이미지 요청 #2] 구조도 이미지 (선택)
  - mermaid 가 GitHub 에서 그려지므로 없어도 됩니다. 포트폴리오 PDF 등 mermaid 가 안 되는 곳에 쓰려면
    docs/architecture.md 의 1장·2장 그림 또는 위 그림을 PNG 로 내보내 docs/images/architecture.png 로 주세요.
-->

노드와 화살표마다의 코드 근거(파일:줄)는 [docs/architecture.md](docs/architecture.md) 에 있습니다.

## 탐지 규칙

| 탐지기 | 입력 이벤트 | 규칙 | 판정 |
| --- | --- | --- | --- |
| `write_exec_boundary` | `TAG_HIT` | 세션이 쓴 파일을 **세션 밖**에서 실행, 쓴 지 10분 이내 | **BLOCK** |
| | | 세션이 쓴 파일을 세션 밖에서 실행, 10분 초과 | SUSPECT |
| | | 세션이 쓴 파일을 **같은 세션**이 실행 (빌드 후 실행 등) | SUSPECT |
| `exec_identity` | `EXEC_PATH` | 규칙 M: 메모리(memfd)에 있는 파일을 실행 | SUSPECT |
| | | 규칙 L: `/tmp`·`/var/tmp` 바로 아래 파일을 다른 이름(링크)으로 실행 | SUSPECT |

- 파일 이름이 아니라 **쓰기 이력(inode)** 으로 연결하므로, 쓴 파일을 이름 변경·하드링크해도 따라갑니다.
- SUSPECT 는 기록만 하고 세션을 끊지 않습니다. 정상 개발 작업(컴파일 후 실행 등)에서도 나기 때문입니다.

## 실제 출력 예시

시나리오 s04 (세션이 살아 있는 동안 호스트가 세션이 쓴 파일을 실행)의 실제 VM 로그를 `tools/report.sh` 로 정리한 결과입니다. 저장소의 fixture 로 root 없이 다시 만들 수 있습니다.

```bash
tools/report.sh tools/fixtures/real_w5_s04 --scenario s04_write_exec_live
```

```
관측 (events.jsonl)
- 이벤트 7줄: EXEC 3, EXEC_PATH 3, TAG_HIT 1

판정 (verdicts.jsonl)
- dummy 판정 3건 제외 (--include-dummy 로 포함)
- 실제 탐지기 판정 1건
- [1]
  - 수준: BLOCK (사후 종료 요청, 실행을 막지 못함)
  - 탐지기: write_exec_boundary
  - 이유: 세션 밖 실행, 쓴 지 0.017초: /var/lib/mycontainer/containers/mycontainer-252515/upper/tmp/payload
  - 이벤트 종류: TAG_HIT
  - 파일을 쓴 세션의 cgroup: 541334
  - 실행한 쪽의 cgroup: 384216 (다름: 세션 밖 실행)
  - 종료 대응: kill/sent (written, errno 0) — 세션 종료를 요청했다
```

<details>
<summary>같은 판정의 원본 JSONL 레코드</summary>

```json
{"schema_version":1,"type":"verdict","session":"20261104-015543-252515","level":"BLOCK","detector":"write_exec_boundary","reason":"세션 밖 실행, 쓴 지 0.017초: .../upper/tmp/payload","event":{"kind":"TAG_HIT","pid":252634,"cgroup_id":541334,"exec_cgroup_id":384216,"tag_write_count":3,"dev":265289730,"ino":526834,"filename":".../upper/tmp/payload"}}
{"schema_version":1,"type":"action","session":"20261104-015543-252515","cgroup_id":541334,"action":"kill","result":"sent","detail":"written","errno":0}
```

가독성을 위해 일부 필드(`logged_at_ms`, `ts_ns`, `tag_ts_ns`)와 경로를 줄였습니다. 전체 형식은 [docs/log-schema.md](docs/log-schema.md), 다른 샘플은 [docs/sample-reports-w5.md](docs/sample-reports-w5.md) 에 있습니다.

</details>

## 빠른 시작

### 요구 사항

- 리눅스: BTF 가 켜진 커널(`/sys/kernel/btf/vmlinux`), cgroup v2, bpffs(`/sys/fs/bpf`)
- `clang`, `llvm`, `libbpf-dev`, `bpftool`, `gcc`, `jq`, libelf·zlib 개발 파일
- `ip`, `iptables`, `sysctl`, `timeout`, `pgrep`
- root 권한 (`sudo`)
- 확인한 환경: aarch64 VM(커널 7.0.0-27) 하나뿐입니다. 다른 CPU 구조나 커널에서는 시험하지 않았습니다. 외부 NIC 이름(`enp0s1`)과 기본 rootfs 경로가 이 VM 에 맞춰 고정되어 있습니다 (아래 세부 사항 참고).

### 빌드와 실행

```bash
cd src && ./build.sh            # eBPF 오브젝트, 로더, 단위 시험 빌드 (vmlinux.h 는 없으면 자동 생성)

# 터미널 1: 감시자(로더)를 먼저 띄운다
sudo ./myc_loader

# 터미널 2: 에이전트 세션 실행
sudo ./run_container.sh agent-run -- /bin/sh -c '/bin/ls /'

# 세션 리포트
sudo ../tools/report.sh /var/lib/mycontainer/sessions/<세션 ID>
```

세션 로그는 `/var/lib/mycontainer/sessions/<세션 ID>/` 의 `events.jsonl`, `verdicts.jsonl`, `meta.json` 에 남습니다.

![로더 시작 화면: 운영 탐지기 2개 등록, kill 모드로 ready](docs/images/loader-ready.png)

<details>
<summary>로더 옵션과 실행 환경 세부 사항</summary>

**로더 인자**: `myc_loader [세션 루트] [--detectors=이름,이름,...] [--no-kill]` (순서 무관)

- `--detectors` 를 생략하면 운영 탐지기(`exec_identity`, `write_exec_boundary`)를 모두 켭니다. 시험용 더미 탐지기(`dummy_block`, `dummy_suspect`)는 이름으로 명시해야 켜집니다.
- `--no-kill` 은 **평가용 관찰 모드**입니다. BLOCK 이어도 세션을 끊지 않고 `action=would_kill`, `result=not_sent` 만 기록합니다. 보호 기능이 꺼지므로 평소에 쓰지 않습니다.
- 켜진 탐지기와 모드는 시작할 때 `[loader] ready (...)` 줄에 나옵니다. 잘못된 인자는 종료 코드 2 로 끝납니다.

**호스트 네트워크 변경**: 브리지 `br0` 이 없으면 세션 실행 때 `br0`(10.0.0.1/24)을 만들고, `net.ipv4.ip_forward=1` 을 켜고, 10.0.0.0/24 를 외부 NIC(`enp0s1` 고정)로 NAT 하는 iptables 규칙을 더합니다. 세션이 끝나도 되돌리지 않습니다.

**rootfs**: 기본 경로는 `/home/dev/practice/mycontainer/busybox_rootfs` 이고 `MYC_ROOTFS` 로 바꿉니다 (`sudo env MYC_ROOTFS=경로 ./run_container.sh ...`). 정상 작업 시나리오(n 시리즈)용 개발 rootfs 는 `tools/make_dev_rootfs.sh` (debootstrap)로 만들고, 컨테이너가 매핑하는 사용자 소유여야 합니다.

**vmlinux.h**: 이미 있으면 다시 만들지 않으므로, 커널을 올린 뒤에는 `src/bpf/vmlinux.h` 를 지우고 다시 빌드합니다.

</details>

### 시험

```bash
tools/run_unit_tests.sh          # root 불필요: C 단위 시험 10개 + 셸 시험 7개
sudo ./run_scenarios.sh          # 실제 로더와 컨테이너로 시나리오 15개
sudo ./run_scenarios.sh --repeat 10 --leak-interval 1   # 반복 실행 + 자원 누수 점검
```

## 검증 결과

| 항목 | 결과 | 근거 |
| --- | --- | --- |
| 시나리오 회귀 | 15개 × 10회 = **150/150 통과**, 약 298초 | [regression-w5.md](docs/regression-w5.md) |
| 자원 누수 | cgroup, netns, veth, mount, 프로세스, 좀비, 감시 맵 항목 등 10개 항목 모두 **증가 0** | 같은 문서 |
| 탐지→종료 지연 (s04, 10회) | 실행→TAG_HIT 1~5 ms, TAG_HIT→kill 요청 0~1 ms. 전체는 w5d3 기록 101~104 ms, w5d5 재실행(아래 화면) 44~69 ms. 차이의 대부분은 측정 도구 `timeout` 의 지연(약 100 ms)이 coreutils 업그레이드로 사라진 것으로 봅니다. 남은 kill 요청→종료 43~66 ms 의 원인은 확인하지 않았습니다 | 같은 문서 |
| 오탐 (정상 작업 5종) | BLOCK 은 n06 1건(알려진 오탐), SUSPECT 는 시나리오당 0~2건, `exec_identity` 판정 0건 | [false-positive-table.md](docs/false-positive-table.md) |

### 시나리오

공격 패턴은 모두 **무해한 동작(빈 스크립트, `true`)으로 치환**했습니다. 실제 위험한 페이로드는 저장소에 없습니다.

| 시나리오 | 내용 | 기대 결과 |
| --- | --- | --- |
| s01 | 세션이 쓴 파일을 세션이 끝난 뒤 호스트가 실행 | BLOCK, 종료 `already_gone` |
| s02 | 세션이 쓴 파일을 같은 세션이 실행 | SUSPECT |
| s04 | 세션이 살아 있는 동안 호스트가 세션이 쓴 파일을 실행 | BLOCK, 종료 `sent`, 종료 코드 137 |
| s06 | memfd 를 `/proc/self/fd/N` 경로로 실행 | SUSPECT (규칙 M) |
| s07 | memfd 를 fd 번호로 직접 실행 (`execveat`) | SUSPECT (규칙 M) |
| s08 | 쓴 파일을 `/tmp/bin/ls` 링크로 위장해 실행 | SUSPECT (규칙 L + 쓰기→실행) |
| s03, s05 | 시험용 BLOCK 으로 살아 있는 세션, TERM 을 무시하는 프로세스 트리를 실제로 끊는지 | 종료 `sent`, cgroup 소멸 |
| s00, s99 | 무해한 명령, 판정 배관 검증 | BLOCK 0 / BLOCK 1 |
| n01, n03~n05 | 정상 작업: 컴파일 후 실행, pip 로컬 설치, git clone + make, 스크립트 실행 | BLOCK 0, SUSPECT 0~2 |
| n06 | 정상 작업: 호스트가 에이전트의 빌드 결과물을 실행 | BLOCK 1 (알려진 오탐을 고정) |

<details>
<summary>회귀 실행 화면 (<code>sudo ./run_scenarios.sh --repeat 10 --leak-interval 1</code>의 끝부분)</summary>

<img src="docs/images/regression.png" alt="회귀 실행 결과: 시나리오 150/150 통과, 지연 요약, 누수 점검 표, ALL PASSED" width="720">

</details>

## 한계

이 프로젝트가 **하지 못하는 것**입니다. 전체 목록과 근거는 [docs/week1-notes.md](docs/week1-notes.md) 에 있습니다.

**차단**
- 판정은 `exec` **이후**에 나옵니다. "차단"은 실행을 막는 것이 아니라, 판정 뒤 세션 cgroup 의 프로세스를 끊어 후속 행동을 멈추는 것입니다.
- 세션 **밖**에서 일어난 실행(호스트가 결과물을 실행)은 세션 종료로 멈추지 못합니다.
- 사람이 의도한 호스트 실행과 자동 실행을 구분하지 못해, 개발자가 에이전트의 빌드 결과물을 직접 실행해도 BLOCK 입니다 (n06).

**관측과 탐지 범위**
- busybox 내장 명령처럼 `execve` 가 없는 동작은 보지 못합니다.
- 세션이 쓴 파일을 인터프리터의 인자로 읽히게 하면(`sh <파일>`) 잡지 못합니다.
- 태그가 없는 파일(세션 밖에서 만든 파일, 로더 재시작 뒤, LRU 로 밀려난 태그)의 실행은 잡지 못합니다.
- 모든 exec 경로가 `security_bprm_check` 를 지나는지는 확인하지 않았습니다. TLS 내용과 네트워크 송신은 보지 않습니다.

**운영**
- 로더가 세션 도중 죽으면 실행 중인 세션은 감시 없이 계속 돕니다. 탐지기가 세그폴트를 내면 로더 전체가 죽습니다.
- 에이전트는 사용자 네임스페이스 안 root 로 실행되며 capability 축소 같은 하드닝은 적용하지 않았습니다.

**평가**
- 오탐·미탐 수치는 이 데모의 rootfs 와 제한된 재현 시나리오 기준이며, 실제 에이전트 워크플로우로 일반화하지 않았습니다. npm 계열(n02)은 측정하지 못했습니다.

## 프로젝트 구조

```
.
├── src/
│   ├── bpf/                    # eBPF 프로그램 (커널)
│   │   ├── watcher.bpf.c       #   on_execve, 맵 정의 (session_cgroups, events, drop_counts)
│   │   ├── write_tag.h         #   on_file_open: 쓰기 태깅 (write_tags)
│   │   ├── tag_hit.h           #   on_bprm_check: 태그된 파일의 실행 → TAG_HIT
│   │   ├── exec_path.h         #   on_exec_path: 요청 이름과 최종 파일 이름 → EXEC_PATH
│   │   └── event.h             #   커널과 로더가 공유하는 이벤트 구조체
│   ├── loader/                 # 로더 (userspace)
│   │   ├── loader.c            #   적재·부착, 링버퍼 poll, 로더 잠금
│   │   ├── dispatcher.c        #   이벤트 → 탐지기 분배
│   │   ├── detectors/          #   탐지기 (파일 하나 = 탐지기 하나)
│   │   ├── verdict_handler.c   #   판정 처리
│   │   ├── kill.c, kill_cgroup.c  # 세션 종료 (cgroup.kill)
│   │   ├── session_log.c, jsonl.c # 세션별 JSONL 기록
│   │   └── test_*.c            #   C 단위 시험
│   ├── mycontainer_run.c       # 컨테이너 런처 (네임스페이스, cgroup 합류, 맵 등록)
│   ├── run_container.sh        # 세션 실행 (netns, veth, 세션 폴더, meta.json)
│   └── build.sh
├── scenarios/                  # 시나리오 15개 (run.sh, expect.json, runtime.json)
├── tools/                      # 리포트, 판정기, 누수 점검, 지연 측정, 셸 시험, fixture
├── docs/                       # 설계 메모, 위협 모델, 한계 목록, 측정 기록
└── run_scenarios.sh            # 시나리오 러너
```

## 로드맵

- [x] **v0.1**: 실행 관측, 쓰기→실행 탐지, 실행 정체성 탐지, kill switch, 시나리오 회귀, 세션 리포트
- [ ] **v0.2**: 네트워크 송신 탐지
- [ ] **v0.3 (실험)**: BPF LSM 으로 커널 안에서 실행 자체를 거부

## 문서

| 문서 | 내용 |
| --- | --- |
| [위협 모델](docs/threat-model-w2.md) | 신뢰 가정, 막는 것과 보는 것, "차단"의 두 가지 의미 |
| [구조도](docs/architecture.md) | 데이터 흐름과 노드·화살표별 코드 근거 |
| [설계 메모 1주차](docs/design-memo-w1.md), [2주차](docs/design-memo-w2.md) | 구조, 인터페이스, 훅 선택과 실험 결과 |
| [exec_identity 시나리오 정의서](docs/exec-identity-scenarios-w4.md) | memfd 실행과 링크 위장 조사, 규칙 설계 |
| [로그 스키마](docs/log-schema.md) | events / verdicts / meta.json 형식 |
| [한계 목록](docs/week1-notes.md) | 해결할 것과 수용한 한계, 항목마다 이유·시점·해결 기록 |
| [오탐 집계표](docs/false-positive-table.md) | 정상 작업 시나리오의 SUSPECT/BLOCK 수 |
| [회귀 실행 기록](docs/regression-w5.md) | `--repeat 10` 결과, 지연, 누수 점검 |
| [세션 리포트 샘플](docs/sample-reports-w5.md) | `tools/report.sh` 의 실제 출력 |

## 개발 방식

- 5주 동안 주차·일차 단위(`w1d1` ~ `w5d5`)로 진행했고, 커밋 제목이 그 기록입니다.
- 구현은 AI 도구와 협업했고, 설계 판단, VM 실행, 검증은 직접 맡았습니다. 설계 메모에는 주요 결정을 누가 정했는지와 근거의 종류(`[VM확인]`, `[추론]`, `[확인필요]`)를 나눠 적었습니다.
- 알게 된 한계는 숨기지 않고 [한계 목록](docs/week1-notes.md)에 쌓았습니다. 해결한 항목에는 해결 커밋의 제목을 적습니다.
