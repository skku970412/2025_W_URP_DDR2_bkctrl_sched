# DDR2 메모리 컨트롤러 · 명령 스케줄링과 뱅크 제어

AXI 요청을 DDR2 명령으로 변환하는 SystemVerilog 컨트롤러입니다. 같은 뱅크에서 행을 바꾸거나 읽기와 쓰기가 섞일 때, 명령을 내보내는 순서가 대기 시간과 공정성에 미치는 영향을 비교합니다.

**7개 접근 시나리오 × 7개 스케줄러 구성**의 [시뮬레이션 로그 49개](script.zip/LOGS/)를 제공합니다. `script.zip`은 압축을 풀 필요 없이 열 수 있는 결과 디렉터리입니다.

![컨트롤러 블록도](DOC/FIG/Block_diagram.png)

| 확인할 내용 | 시작점 |
| --- | --- |
| 뱅크 상태와 타이밍 제약 | [SAL_BK_CTRL.sv](STEP2/RTL/SAL_BK_CTRL.sv) |
| 뱅크 간 명령 선택과 타이밍 카운터 | [SAL_SCHED.sv](STEP2/RTL/SAL_SCHED.sv) |
| 행 충돌, 편중 접근, 혼합 트래픽 등 테스트 조건 | [테스트벤치 안내](STEP2/SIM/TB/README_TB.md) |
| 스케줄러별 빌드 및 실행 | [스크립트 안내](script/README.md) |

로그를 비교할 때는 같은 시나리오에서 스케줄러만 바꾸세요. 예를 들어 [FAIRNESS의 RR 로그](script.zip/LOGS/sim_FAIRNESS_RR.log)와 [REF_V3 로그](script.zip/LOGS/sim_FAIRNESS_REF_V3.log) 끝의 `rd_p99`와 ID별 완료 건수를 함께 확인하면 긴 대기와 처리 편중을 구분할 수 있습니다.

<details>
<summary>전체 시스템 구성도</summary>

![시스템 개요](DOC/FIG/Overview.png)

</details>

## 목차
- [프로젝트 개요](#프로젝트-개요)
- [핵심 기능](#핵심-기능)
- [아키텍처 요약](#아키텍처-요약)
- [프로토콜 및 스펙](#프로토콜-및-스펙)
- [타이밍 파라미터](#타이밍-파라미터)
- [Row Open 정책](#row-open-정책)
- [Read Out-of-Order 처리](#read-out-of-order-처리)
- [시뮬레이션 실행](#시뮬레이션-실행)
- [디렉터리 구조](#디렉터리-구조)
- [라이선스](#라이선스)

## 프로젝트 개요
- APB로 컨트롤러 설정(타이밍 파라미터, 상태/디버그 레지스터 등)
- AXI로 DRAM 접근 요청 수신
- 요청을 스케줄링하고 DDR2 명령으로 변환하여 DDRPHY로 전달
- DDRPHY가 서브-사이클 타이밍을 만족하도록 신호를 제어

## 핵심 기능
- AMBA AXI/APB 기반 인터페이스
- DDR2 커맨드 스케줄링 및 타이밍 제약 검증
- DFI(단순화 버전) 기반 DDRPHY 연결
- Row Open 정책 및 타이밍 카운터 관리
- 동일 ID 순서 보장을 위한 Read Out-of-Order 제어

## 아키텍처 요약
- 컨트롤러는 AXI 요청을 수신하고, 내부 스케줄러가 DRAM 명령으로 변환합니다.
- APB는 설정/상태 레지스터 접근에 사용됩니다.
- DDRPHY는 컨트롤러의 커맨드 타이밍을 물리 계층 신호로 정밀 변환합니다.

## 프로토콜 및 스펙
- AMBA AXI/APB: 온칩 인터커넥트 표준
- DFI: 컨트롤러-DDRPHY 간 표준 인터페이스(단순화 버전 사용)
- DDR2: JEDEC JESD79-2F

## 타이밍 파라미터
### ACT/REF 전에 만족해야 하는 조건
- (Intra-bank) `tRC`, `tRP`, `tRFC`
- (Inter-bank) `tRRD`, `tFAW`

### READ 전에 만족해야 하는 조건
- (Intra-bank) `tRCD`, `tWTR` (자세히: `(CL-1) + (BL/2) + tWTR`)
- (Inter-bank) `tCCD`

### WRITE 전에 만족해야 하는 조건
- (Intra-bank) `tRCD`
- (Inter-bank) `tCCD`

### PRECHARGE 전에 만족해야 하는 조건
- (Intra-bank) `tRAS (min)`, `tRTP`, `tWR`

## Row Open 정책
- 동일 Row 재접근 성능을 위해 `ROW_OPEN_CNT` 사이클 동안 Row를 유지합니다.
- Row hit 시 카운터를 리셋하여 Row를 더 오래 유지합니다.
- Row miss 또는 카운터 만료 시 Row를 닫습니다.

## Read Out-of-Order 처리
- AXI는 동일 ID 요청에 대해 in-order 서비스가 필요합니다.
- 서로 다른 ID는 out-of-order 처리가 가능합니다.
- 각 요청에 ID별 시퀀스 번호를 부여하여, 마지막 스케줄 번호 + 1을 넘는 RD 명령은 지연합니다.

## 시뮬레이션 실행
`script` 폴더에 VCS/Verdi 기반 실행 스크립트가 있습니다. 컴파일 스크립트는 이전 실행 디렉터리를 다시 만듭니다. 보존할 결과는 실행 전에 다른 경로로 복사하세요. (Linux/WSL 환경 권장)

```bash
cd script
bash run.compile 1   # STEP1 컴파일
bash run.sim 1       # STEP1 시뮬레이션

bash run.compile 2   # STEP2 컴파일
bash run.sim 2       # STEP2 시뮬레이션

./run.verdi 2     # 파형/디버깅
```

## 디렉터리 구조
```
DOC/FIG/        # 시스템 개요 및 블록 다이어그램
STEP1/          # 1단계 RTL/SIM
STEP2/          # 2단계 RTL/SIM
script/         # 컴파일/시뮬레이션 스크립트
LICENSE
README.md
```

## 라이선스
라이선스는 `LICENSE`를 참고하세요.
