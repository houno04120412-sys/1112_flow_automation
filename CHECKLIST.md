# Flow CDP 연결 복구 검증

- [x] 목표, 입력, 오류 처리와 통과 기준을 PLAN.md에 기록했다.
- [x] 회귀 테스트와 생성·검사 도구 셀프 테스트를 통과했다.
- [x] 쇼츠 프로젝트의 실제 프롬프트 5건과 기존 실행 기록을 넣어 `flow-run --doctor`에서 `READY`를 확인했다.
- [x] 첫 연결에 만료된 주소를 주입한 뒤 새 주소로 실제 Chrome에 1.34초 만에 재연결했다.
- [x] Windows WSL 설정과 실행 중인 WSL 모두 `mirrored`이며, `flow-browser start`는 기존 Chrome을 재사용했다.
- [x] 연결 복구는 코드로 처리하며 DeepSeek 및 이미지 모델 호출은 추가되지 않았다. 실행 방법과 장애 대응은 WORKFLOW.md 및 flow-image 스킬에 기록했다.

진행 중인 배치를 위해 전용 Chrome을 계속 실행했다. Chrome을 종료한 뒤 실제로 다시 띄우는 시나리오는 이번 검증 범위에서 다루지 않았다.
