# DDR2 메모리 컨트롤러 · 뱅크 제어와 명령 스케줄링

AXI 요청을 DDR2 명령으로 바꾸는 SystemVerilog 컨트롤러입니다. 같은 메모리 요청을 받아도 스케줄러가 명령 순서를 다르게 정하면, 일부 요청이 평균보다 얼마나 더 오래 기다리는지가 달라집니다.

[RTL](STEP2/RTL/) · [테스트벤치](STEP2/SIM/TB/README_TB.md) · [시뮬레이션 로그 49개](script.zip/LOGS/) · [실행 스크립트](script/README.md)

## 1. 같은 요청을 두 스케줄러에 넣었을 때

라운드 로빈(RR)과 대기 시간 보정, BLISS, 쓰기 일괄 처리 정책을 적용한 REF_V3를 비교했습니다. 표의 링크에서 각 실행의 원본 로그를 확인할 수 있습니다.

| 시나리오 | 완료한 읽기 수 | RR 평균 / P99 | REF_V3 평균 / P99 |
| --- | ---: | ---: | ---: |
| ID별 요청량 차이 | 80 | [13 / 17](script.zip/LOGS/sim_FAIRNESS_RR.log) | [13 / 18](script.zip/LOGS/sim_FAIRNESS_REF_V3.log) |
| 같은 뱅크 내 행 충돌 | 64 | [28 / 31](script.zip/LOGS/sim_ROW_CONFLICT_RR.log) | [28 / 31](script.zip/LOGS/sim_ROW_CONFLICT_REF_V3.log) |
| 특정 뱅크에 요청 집중 | 128 | [14 / 31](script.zip/LOGS/sim_HOTSPOT_RR.log) | [14 / 31](script.zip/LOGS/sim_HOTSPOT_REF_V3.log) |

지연 단위는 사이클입니다. `FAIRNESS`의 평균은 둘 다 13이지만, P99는 RR이 1사이클 짧습니다. [통계 계산 코드](STEP2/SIM/TB/SAL_TB_COMMON.svh)는 평균을 정수로 출력하고, 80개 표본에서는 정렬된 마지막 값을 P99로 선택합니다. 이 차이만으로 모든 트래픽에서 RR이 더 빠르다고 결론 내리기는 어렵습니다.

## 2. AXI 요청이 DDR2 명령이 되는 과정

![컨트롤러 블록도](DOC/FIG/Block_diagram.png)

1. APB로 타이밍과 동작 조건을 설정합니다. [주소 디코더](STEP2/RTL/SAL_ADDR_DECODER.sv)는 AXI 주소를 뱅크·행·열로 나눕니다.
2. [뱅크 컨트롤러](STEP2/RTL/SAL_BK_CTRL.sv)가 열린 행과 요청 주소를 비교합니다. 같은 행을 재사용할 수 있으면 읽기나 쓰기를 요청하고, 행이 다르면 기존 행을 닫을 시점을 정합니다.
3. [스케줄러](STEP2/RTL/SAL_SCHED.sv)가 뱅크 간 타이밍과 명령 우선순위를 고려해 하나를 선택합니다. [명령 인코더](STEP2/RTL/SAL_CTRL_ENCODER.sv)가 명령을 PHY에 전달할 형식으로 변환합니다.
4. 읽기 요청에는 ID별 순서 제약이 있습니다. 서로 다른 ID의 요청은 순서를 바꿀 수 있고 같은 ID의 요청은 선행 요청을 앞지르지 않도록 제어합니다.

<details>
<summary>전체 구성도와 명령별 타이밍 조건</summary>

![시스템 개요](DOC/FIG/Overview.png)

| 명령 | 확인할 타이밍 |
| --- | --- |
| 행 활성화와 리프레시 | `tRC`, `tRP`, `tRFC`, `tRRD`, `tFAW` |
| 읽기 | `tRCD`, `tWTR`, `tCCD` |
| 쓰기 | `tRCD`, `tCCD` |
| 프리차지 | `tRAS`, `tRTP`, `tWR` |

`ROW_OPEN_CNT`로 열린 행을 유지할 시간을 조절합니다. 다음 요청의 행이 다르거나 카운터가 만료되거나 리프레시가 대기하면 행을 닫을 조건을 검사합니다.

</details>

## 3. 실험 조건 선택

[7가지 접근 패턴](STEP2/SIM/TB/)은 행 적중, 행 충돌, 뱅크 교차 접근, 무작위 접근, 집중 접근, 읽기·쓰기 혼합, ID별 요청량 차이로 구성됩니다.

| 비교 대상 | 바뀌는 조건 |
| --- | --- |
| `fcfs`, `cas_cnt`, `rr` | 기본 명령 선택 기준 |
| `ref_v0` → `ref_v1` | 오래 기다린 요청의 우선순위 보정 |
| `ref_v1` → `ref_v2` | BLISS 정책 추가 |
| `ref_v2` → [`ref_v3`](STEP2/RTL/SAL_SCHED_REF_V3_FINAL.sv) | 쓰기 요청 일괄 처리 추가 |

특정 정책의 효과만 보려면 접근 패턴을 고정하고 인접한 두 버전을 비교합니다. 지연은 `rd_avg`와 `rd_p99`로, 공정성은 `fairness_jain`과 ID별 발행·완료 건수로 확인합니다.

## 4. 같은 조건으로 다시 실행하기

VCS가 설정된 환경에서 저장소 루트를 기준으로 실행합니다. 컴파일 스크립트는 기존 실행 디렉터리를 다시 만들므로 유지할 결과는 실행 전에 다른 경로에 보관하세요.

```bash
cd script
bash run.compile_scn_fairness_sched_rr
bash run.sim_scn_fairness_sched_rr
bash run.compile_scn_fairness_sched_ref_v3
bash run.sim_scn_fairness_sched_ref_v3
```

새 결과는 `script/LOGS/`에 생성됩니다. 기존 결과는 [script.zip/LOGS/](script.zip/LOGS/) 디렉터리에 있습니다. 기본 단계별 컴파일, Verdi 파형 확인, 전체 조합 실행은 [스크립트 안내](script/README.md)를 참고하세요.

[STEP1](STEP1/) · [STEP2](STEP2/) · [라이선스](LICENSE)
