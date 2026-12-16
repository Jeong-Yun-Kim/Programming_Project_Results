# Context-Adaptive NMPC 실험 기록과 재분석

[통합 자율주행 및 정밀주차 프로젝트(Main)](https://github.com/Jeong-Yun-Kim/Programming_Project)의 CARLA Town05 실험 자료다. 제어기 코드, 평가기, 분석 스크립트와 발표 그래프는 Main에서 관리한다. 이 저장소에서는 실행 ID로 입력 데이터와 성공·중단 기록을 찾을 수 있다.

**[제출 패키지 36개 파일](final_nmpc_submission_20261216/)부터 확인한다.** 2026년 12월 15일에 기록한 실험에서 발표 표와 그림을 재현할 자료를 선별했다. [분석표](analysis/)에는 원본 입력과 대조할 결과를, [SHA256SUMS](SHA256SUMS)에는 두 폴더의 파일별 체크섬을 담았다. 전체 실행 원본과 과거 개발 이력은 별도로 보관한다.

## 먼저 열어 볼 파일

| 확인할 질문 | 제출 패키지 | 대응하는 Main 자료 |
|---|---|---|
| 같은 조건에서 세 제어기는 어떻게 달랐나? | [comparison.csv](final_nmpc_submission_20261216/comparison.csv)에서 `block=1`, `accepted=True`인 세 행을 읽는다. | [공통 평가 기준](https://github.com/Jeong-Yun-Kim/Programming_Project/blob/main/docs/controller_comparison.md) |
| 어떤 시도가 주행 전에 끝났나? | [attempts.json](final_nmpc_submission_20261216/attempts.json)의 17개 기록에서 `stage`, `status`, `failure_stage`, `parking_started`를 함께 본다. | [시행별 결과와 분모](https://github.com/Jeong-Yun-Kim/Programming_Project/tree/main/docs/studies/nmpc_ablation) |
| 회전할 때 α가 어떻게 변했나? | [첫 R2/A 시행](final_nmpc_submission_20261216/01-R2-A-20261215T130643_962828Z/)의 `control.csv`와 `context.csv`를 대조한다. | [가중치와 추종 오차 그래프](https://github.com/Jeong-Yun-Kim/Programming_Project/tree/main/docs/studies/final_nmpc) |
| β ON/OFF는 무엇을 비교했나? | [P1/A 실제 주차](final_nmpc_submission_20261216/01-P1-A-mission-20261215T135803_139343Z/)의 상태·직전 입력·참조를 같은 조건에서 다시 푼다. | [β 비용 적용 전후의 예측 그림](https://github.com/Jeong-Yun-Kim/Programming_Project/blob/main/docs/studies/final_nmpc/figures/04-goal.png) |
| 시연 중 어디에서 시간이 걸렸나? | [timing.csv](final_nmpc_submission_20261216/timing.csv)와 [observer.json](final_nmpc_submission_20261216/observer.json)에서 풀이·콜백과 명령 수신 시차를 구분한다. | [12월 15일 리허설](https://github.com/Jeong-Yun-Kim/Programming_Project/blob/main/docs/final_host_rehearsal.md) |
| 원본과 어떻게 연결되나? | [sources.sha256.json](final_nmpc_submission_20261216/sources.sha256.json)은 추출 전 원본 상대 경로와 SHA-256을 기록한다. | [추출·검산 코드](https://github.com/Jeong-Yun-Kim/Programming_Project/blob/main/scripts/prepare_final_nmpc_data.py) |

## 데이터 범위

패키지의 [설명](final_nmpc_submission_20261216/README.md)과 위 표에 연결한 CSV 2개·JSON 3개가 최상위 6개 파일이다. 하위 폴더 앞의 숫자는 블록, R/P는 도로/주차 시나리오, 끝의 `Z`는 UTC 시각을 뜻한다.

- **도로 7개 폴더 × 2개 파일**에는 완료한 R1 직선 20 m와 R2 첫 회전 포함 85 m의 제어·문맥 시계열이 있다. R1/A의 출발 전 실패는 시행 목록에 남아 있다.
- **주차 4개 폴더 × 4개 파일**에는 `parking_control.csv`, `context.csv`, `context_horizons.jsonl`, `reference.json`이 있다. 최종 구간의 FOLLOW 중 스케줄러 β가 양수인 42개 상태와 예측 참조·목표를 담았다. 전체 주차 궤적이나 독립 시행 42회를 뜻하지 않는다.

### 분석표와 원본의 관계

| 분석 자료 | 확인할 내용 |
|---|---|
| [road.csv](analysis/road.csv) · [alpha.csv](analysis/alpha.csv) | 완료한 도로 시행별 오차와 jerk, R2의 α와 적용 가중치 |
| [replay.csv](analysis/replay.csv) · [predictions.csv](analysis/predictions.csv) | 42개 상태 × 4개 정책의 예측 결과와 그림에 사용한 좌표 |
| [timing.csv](analysis/timing.csv) | 리허설별 집계값. 제출 패키지의 같은 이름 파일은 개별 풀이 기록이다. |
| [coverage.csv](analysis/coverage.csv) | 계획·시도·완료·실패·미시행 수와 shadow 승인 횟수 |

제출 패키지의 36개 파일은 동결 당시 사본과 바이트가 같다. `sources.sha256.json`의 35개 경로는 추출 전 원본을 식별한다. 원본 위치는 이 저장소에서 열리지 않는다. 배포 파일의 무결성은 루트의 `SHA256SUMS`로 확인한다. 분석표는 Main의 [발표 데이터](https://github.com/Jeong-Yun-Kim/Programming_Project/tree/main/docs/studies/final_nmpc/data)와 [시행 수 집계](https://github.com/Jeong-Yun-Kim/Programming_Project/blob/main/docs/studies/nmpc_ablation/tables/coverage.csv)에서 가져왔다. 공식 비교 표는 제출 패키지에 한 번만 넣었다.

## 비교 기준과 실패 기록

**공식 비교**는 Stock(도로 MPC·PID와 기존 주차 추종기), Fixed(공통 NMPC의 고정 가중치), Adaptive(α·β 적용)를 동일 조건 한 블록에서 각 1회 완주한 결과다. `comparison.csv`의 5행에는 블록 0 파일럿 1회와 블록 1의 Stock 준비 실패 1회도 있다. 미출발 행의 빈 오차를 0으로 채우지 않는다.

**Ablation**에서는 F가 고정, A가 α Only, B가 β Only, AB가 두 정책을 함께 쓰는 조건이다. 도로에서는 β가 0이다. 주차의 `mode`는 평가 대상이고 `applied_arm`은 실제 제어에 쓰인 모드다. 스케줄러가 계산한 β와 실제 비용에 곱한 β도 구별해야 한다.

| 단계 | 판정과 해석 |
|---|---|
| `road` | 8회 중 7회 완료. R2는 F/A 각 2회이며 내부 CTE RMSE 평균이 A에서 약 6.1 mm 감소하고 명령 jerk RMS는 약 28% 증가했다. |
| `prepare` | 선행 검증 1세트다. 실제 주차 비교의 완주 횟수에서 제외한다. |
| `shadow` | 5회 중 3회 통과. 완료한 3회는 F가 차량을 제어하고 후보 정책은 관찰만 했다. |
| `mission` | 실제 제어 계획 16건 중 3건 시도, P1/A 1건만 주차 완료. 나머지 13건은 미시행이다. |

완료한 주차 4개 원본의 42개 상태에 각각 F/A/B/AB를 적용한 168개 풀이에서 B−F와 AB−A를 비교한다. 원본별 **예측** 목표 위치 오차 평균이 약 3.0~4.4 cm 줄었다. 실제 β OFF/ON 주차 완주 쌍은 확보하지 못했다. 실측 10 cm 목표 역시 미달성이다.

발표 시연은 별도 집계다. 12월 15일 준비 16세션 중 수동 출발은 10회, 완주는 5회였다. 그중 마지막 HUD OFF 2회가 모두 완주했다. `timing.csv`에는 이 두 성공 세션의 도로 풀이 시도만 있다. [중단 원인과 명령 신선도](https://github.com/Jeong-Yun-Kim/Programming_Project/blob/main/docs/final_demo_stability.md)도 함께 확인한다.

## 표와 그림 다시 만들기

[Main 기준 소스](https://github.com/Jeong-Yun-Kim/Programming_Project/tree/079911ae8a7bb55f0f04d397cfeb0c47d6142b9b)와 [기본 의존성](https://github.com/Jeong-Yun-Kim/Programming_Project/blob/main/requirements.txt), [CasADi 3.7.2](https://github.com/Jeong-Yun-Kim/Programming_Project/blob/main/requirements-nmpc.txt)를 갖춘 Python 3.10 가상환경을 준비한다. 발표 그림의 한글 글꼴은 Noto Sans CJK를 사용했다. 두 저장소를 홈 디렉터리 아래 나란히 두었다고 가정한다. Main 내부의 `results/`는 실행 기록용으로 남겨 둔다. 재분석에는 CARLA 서버나 ROS 노드가 필요 없다.

```bash
(
set -e
results_dir="$HOME/Programming_Project_Results"
(cd "$results_dir" && sha256sum -c SHA256SUMS)
cd "$HOME/Programming_Project"
export OPENBLAS_NUM_THREADS=1
packet="$results_dir/final_nmpc_submission_20261216"
out=$(mktemp -d)
.venv/nmpc/bin/python scripts/prepare_final_nmpc_data.py derive "$packet" "$out/data"
.venv/nmpc/bin/python scripts/plot_final_nmpc.py "$out/figures" --data "$out/data"
diff -rq docs/studies/final_nmpc/data "$out/data"
diff -rq docs/studies/final_nmpc/figures "$out/figures"
printf '%s\n' "$out"
)
```

두 스크립트는 각각 새 출력 경로를 요구한다. 표 6개와 PNG·SVG 각 6개가 Main의 파일과 같으면 `diff`가 아무것도 출력하지 않는다. 다른 라이브러리나 글꼴을 쓰면 그림이 달라질 수 있다. `comparison.csv`는 기존 집계를 복사한다. `coverage.csv`는 별도 시행 집계이므로 위 명령의 출력에 들어가지 않는다. 전체 원시 프레임에서 공통 평가기를 다시 실행하려면 별도 보관한 원본이 필요하다.

## 지표와 사용 시 주의사항

- **CTE RMSE(m)**는 유효 시간 동안 횡오차 제곱을 적분하고 시간으로 나눈 뒤 제곱근을 취한다. 공식 비교는 차량 원점과 활성 참조 선분을 사용한다. 주차는 기어가 일치하는 FOLLOW 구간에서 각 구간 첫 프레임을 제외한다. R2 내부 참조와 측량 경로 기준 오차는 각각 다른 열이다.
- **명령 jerk RMS(m/s³)**는 연속된 가속도 명령의 시간 차분에서 구한다. 실측 가속도 기반 jerk와 구분한다. Ablation은 실패한 풀이, 구간 경계와 0.2초 초과 공백에서 적분을 끊는다.
- **최종 위치(m)·방향(°)**은 정차 후 실측 평면 거리와 각도 차의 절댓값이다. 재최적화의 `predicted_goal_node_position_m`은 후륜축 기준 목표 노드의 예측 오차다.
- **풀이 시간(ms)**은 최적화 호출의 경과 시간이다. 콜백 간격, 같은 stamp의 제안→gate 수신 시차, 차량에 실제 반영되기까지의 지연은 각각 다르다.
- 이 패키지는 오프라인 분석용이다. 실제 차량 제어에 필요한 승인 기록으로 사용할 수 없다.
