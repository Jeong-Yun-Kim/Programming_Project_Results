# 2026-12-16 발표 근거 발췌

CARLA 0.9.16 Town05에서 12월 15일에 이미 취득한 기록의 오프라인 사본이다. 메인 저장소의 scripts/prepare_final_nmpc_data.py가 생성했다. sources.sha256.json은 추출 전 결과 저장소 기준 상대경로와 원본 파일 SHA-256이다. 패킷은 live 선행 승인에 쓰이지 않는다.

- attempts.json은 성공·중단·준비를 포함한 17개 기록의 실행 ID와 단계를 보존한다.
- 완료한 도로 7회는 원본 control.csv와 context.csv를 포함한다. 미출발 1회는 원장에 남는다.
- 완료한 주차 4회(실제 A 1회, 후보를 관찰하면서 실제 F로 주차한 3회)는 시각·단계·segment가 일치하고 스케줄러 β가 양수인 FOLLOW 행 전체와 실측 목표를 포함한다. 이 42개 상태는 예측 실험의 입력이다.
- comparison.csv에는 공통 평가기의 pilot·준비 실패·등록 시행이 함께 있다. 공식 세 모드 비교는 block 1의 accepted 완주만 사용한다. 이 배포 사본에서 mission/context/full은 원본 실행 디렉터리 이름이다.
- timing.csv는 마지막 두 수동 리허설의 도로 solve 시도 행이다. observer.json의 값은 동일 stamp로 대응된 독립 관측기 수신 통계이다.

원본 대용량 시계열, 개인 호스트 정보, 바이너리·PCD는 포함하지 않는다. 메인 저장소에서 이 폴더와 새 출력 경로를 scripts/prepare_final_nmpc_data.py derive의 인자로 주면 발표 그림에 사용한 표를 다시 만들 수 있다.
