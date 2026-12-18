# 에이전트 절차 — Flow 나노바나나 대량 생성

에이전트는 이 순서만 따른다. 반복 작업은 스크립트가 하고, 토큰은 1단계(기획)와 5단계(몽타주 판정)에만 쓴다.

## 0. 준비 (세션당 1회)
- 브라우저는 Aside가 아니라 **Flow 전용 Windows Chrome**(자동화 전용 프로필)이다. WSL의 Playwright가 DevTools 포트 `127.0.0.1:9222`로 붙는다(WSL `networkingMode=mirrored` 필요). 실행: `python3 tools/flow_browser.py start`(이미 실행 중이면 새로 띄우지 않음), 확인: `python3 tools/flow_browser.py check`. 직접 띄울 때는 `"/mnt/c/Program Files/Google/Chrome/Application/chrome.exe" --remote-debugging-port=9222 --remote-allow-origins=http://127.0.0.1:9222 '--user-data-dir=C:\Users\houno\AppData\Local\flow-automation\chrome-profile' --no-first-run --no-default-browser-check --disable-background-timer-throttling --disable-backgrounding-occluded-windows --disable-renderer-backgrounding`.
- 이 프로필은 사용자가 직접 Google에 로그인해 둔 것이다. 로그아웃·쿠키 삭제·프로필 삭제를 하지 않는다. 로그인 만료·캡차는 사용자에게 넘겨, 작업 표시줄에서 전용 Chrome 창을 열어 직접 처리하게 한다.
- 화면에 띄우지 않는다: `--no-startup-window`로 창 없이 시작하고, Flow 탭은 CDP로 최소화된 비활성 새 창에 연다. 연결할 때마다 전용 Chrome 창을 최소화한다. 헤드리스 모드는 Flow의 reCAPTCHA·계정 제재 위험 때문에 쓰지 않는다(2026-11-16 실측: 생성 중 1초 간격 포커스 샘플 45회 중 전용 Chrome 0회, 최소화 상태로 생성·다운로드 정상).
- Flow 프로젝트는 작업 폴더(현재 위치를 담은 `~/project_wsl/<이름>`, 그 밖이면 현재 폴더)마다 하나를 자동으로 쓴다. 첫 생성 때 폴더 이름을 제목으로 새 프로젝트를 만들어 `<작업 폴더>/.flow_project.json`에 저장하고 이후 재사용한다. 우선순위: `--project-url`(그 폴더에 기억) > `FLOW_PROJECT_URL` > 이어서 실행하는 `--run`의 `manifest.json` `project_url` > 저장된 폴더 프로젝트 > 새로 생성. `--new-project`는 새로 만들어 폴더 프로젝트를 바꾸고 이전 것은 `previous`에 남긴다. `--project-dir`·`--project-title`로 폴더·제목을 바꿀 수 있다.
- 전용 Chrome이 꺼져 있으면 생성 명령이 창 없이 자동으로 띄운다.
- 연결 진단: `python3 tools/flow_run.py --doctor`. CDP 연결·Google 로그인·프로젝트 페이지 준비(프롬프트 입력창, 프로젝트가 아직 없으면 Flow 홈의 `새 프로젝트` 버튼)를 확인하며, `READY`가 아니면(종료코드 1) 생성하지 않는다. 생성 명령에도 같은 자동 사전 검사가 적용된다.
- `flow-browser check`는 CDP HTTP 응답을 확인한다. 실제 연결은 `/json/version`에서 확인한 브라우저 WebSocket 주소를 사용한다. 접속에 실패하면 새 주소를 조회해서 한 번 더 연결하며, 두 번 실패하면 조회(`discovery`)와 접속(`WebSocket attach`) 중 실패한 단계를 기록한다.
- CDP가 응답하지 않으면 WSL에서 `wslinfo --networking-mode`가 `mirrored`인지 확인하고 `flow-browser start`로 시작 결과를 확인한다. 시작 실패 상태는 생성 실행의 `manifest.json`에도 기록된다. 전용 Chrome을 수동으로 재시작하기 전에는 진행 중인 Flow 배치가 없는지 확인한다.
- Pillow·Playwright는 프로젝트 venv에 둔다: `python3 install.py`가 `pillow==12.0.0`·`playwright==1.65.2`를 설치한다(브라우저 내려받기 불필요). `review.py`는 `.venv/bin/python`으로 실행한다.
- 셀프 테스트: `python3 tools/flow_run.py --self-test`, `.venv/bin/python tools/review.py --self-test`가 둘 다 `PASS`여야 한다.
- 마우스·키보드를 빼앗지 않는다: 전용 Chrome의 백그라운드 탭에 CDP로 클릭·입력하고 창을 앞으로 가져오지 않는다. 생성은 `nohup ... &`로 백그라운드에서 돌리고 로그 파일만 읽는다.
- 배치 하나는 CDP 연결 하나로 처리한다(옛 `aside repl` 120초 제한 없음). 다운로드는 실행마다 Windows 임시 폴더(`C:\Users\houno\AppData\Local\flow-automation\downloads\run-…`)로 받아 `/mnt/c`로 읽는다. 2K 다운로드는 count 2 이하로 둔다.
- 다운로드는 한 번에 하나만 진행한다. 프로젝트 화면에서 시작된 것으로 확인된 다운로드만 받고, 다운로드가 시작되지 않거나 끝나지 않거나 취소되면 배치를 멈춘다(`fatal: download_unresolved`). 그 항목은 Flow에서 결과를 확인한 뒤 `--force`로만 다시 만들고, 아직 제출하지 않은 항목은 그대로 이어서 실행한다. 다른 탭이나 사용자가 받은 파일은 가져가거나 지우지 않고, 남은 파일은 실행 끝에 `staging_leftovers`로 알려 준다.
- 전용 Chrome에서 사람이 직접 다운로드하지 않는다. 같은 프로젝트 화면의 수동 다운로드가 자동 다운로드 순간과 겹치면 구분할 수 없어 그림이 뒤바뀔 수 있다(2026-11-16 사용자 결정으로 감수한 위험).

## 1. 기획 (Claude)
- 일관성 기준: 캐릭터/제품마다 "고정 블록"(외형·의상·팔레트·조명·렌즈·화풍)을 한 번 정하고 모든 프롬프트 앞에 그대로 붙인다. 장면별로 바뀌는 것은 행동·배경·구도만 둔다.
- 기준 이미지가 필요하면 먼저 1~4장을 생성해 하나를 고르고, 그 타일의 Flow 제목(`manifest.json`의 `titles`)을 `ref_title`로 쓴다.
- 외부에서 만든 기준 이미지나 기존 캐릭터 시트는 `{"id":"s001","prompt":"...","ratio":"9:16","count":1,"ref_file":"/path/to/cast.png"}`처럼 지정한다. `ref_file`은 JSONL 기준 상대 경로도 받으며, PNG·JPEG·WebP(20 MiB 이하)를 실제 Flow 소재로 첨부한다. 같은 프로젝트의 기존 타일을 참조할 때는 `ref_file` 대신 `ref_title`을 쓴다. `ratio`·`count`·참조·`quality`(`"1k"`|`"2k"`)는 생략할 수 있다. 프롬프트는 영어가 안정적이다.

## 2. 생성
```
python3 tools/flow_run.py prompts.jsonl --ratio 1:1 --count 2 --quality 1k
```
- 같은 `--run <dir>`로 다시 실행하면 `done` 항목은 건너뛰고 나머지만 이어서 한다. 강제로 다시 만들 때는 `--force`.
- 제출 여부가 불명확한 항목은 자동 재제출하지 않고 종료코드 3으로 알린다. 먼저 Flow에서 결과를 확인한다. `--force`는 완료된 항목도 다시 만들므로, 필요한 항목만 담은 입력 파일로 범위를 제한한 뒤 사용한다. 다시 받은 이미지는 기존 파일을 덮지 않고 `a_1.v2.jpg`처럼 새 이름으로 저장된다.
- 1080 결과물이 필요하면 `--quality 2k`로 받는다(1K는 1080보다 작다).
- 종료코드 2는 치명 정지다(`fatal` 이름: `transport_unavailable`·`login_required`·`project_create_failed`·`flow_not_ready`·`settings_mismatch`·`transport_error`·`problem_text`·`incomplete_item`·`download_unresolved`). `manifest.json`의 `fatal`과 `logs/`를 확인하고, 원인이 풀리기 전에는 다시 실행하지 않는다.
- 연결 실패 시 다른 이미지 모델이나 유료 API로 자동 전환하지 않는다. 실패 원인을 보고하고 대체 모델 사용은 사용자 승인 뒤에만 한다.
- 운영 한도: 한 번 실행에 최대 280개 프롬프트(`--max-items`), 프롬프트 사이 5~12초, 30개마다 1~3분 휴식(기본값). 기본값을 낮추지 않는다.

## 3. 자동 검사
```
.venv/bin/python tools/review.py check <run>
```
`FAIL` 사유(누락·손상·작은 크기·빈 이미지·중복)가 있는 항목은 판정 없이 바로 재생성 목록에 넣는다.

## 4. 몽타주
```
.venv/bin/python tools/review.py montage <run>            # 전체
.venv/bin/python tools/review.py montage <run> --ids s003,s010   # 일부
```

## 5. 판정 (Claude)
- `montage_NN.jpg`만 본다. 원본 이미지를 한 장씩 열지 않는다.
- 항목별로 합격/불합격과 사유(일관성 이탈·손·글자·구도·화질)를 정하고, 불합격은 프롬프트를 고쳐 `redo.jsonl`에 쓴다. 같은 `id`에 `_2` 같은 접미사를 붙여 새 id로 만든다.
- 수정이 필요한 합격 후보는 그 타일 제목을 `ref_title`로 붙이고 바꿀 점만 적은 프롬프트로 `redo.jsonl`에 넣는다(참조 기반 수정).

## 6. 재생성
`redo.jsonl`로 2단계를 같은 `--run`에 다시 실행 → 3~5단계 반복. 같은 장면이 두 번 연속 불합격하면 프롬프트 방향을 바꾸거나 사용자에게 보고한다.

## 7. 납품
```
.venv/bin/python tools/review.py fit <run> --size 1080x1920   # 또는 1080x1080, 1920x1080
```
합격한 항목만 `final_<WxH>/`에서 전달한다. 원본은 고치지 않는다.
2K는 Flow 내장 다운로드로 받는다(위 2단계). 2K가 `no_begin`으로 멈추면(2026-12-11) 전용 Chrome을 재시작하고 1K로 확보한다. 4배처럼 큰 확대는 Magnific으로 한다.

### 가시 워터마크가 있는 컷
- 먼저 다운로드 원본을 확인한다. 원본에 표시가 없으면 기본 `fit`만 쓴다. 표시가 있다면 Flow 프로필의 `Visible watermarking` 옵션이 계정에서 허용되는지 확인하고, 끌 수 있으면 공식 설정을 우선한다. [Google Flow 도움말](https://support.google.com/flow/answer/16353333?hl=en) 기준으로 한국에서는 Google One AI Ultra 20x가 아니면 가시 표시가 자동 적용된다.
- 표시를 유지해야 하는 용도에는 크롭을 적용하지 않는다. 편집이 허용되고 좌하단이 여백인 컷만, 몽타주 라벨과 표시 위까지 잘라낼 **원본 기준 하단 픽셀 수**를 컷마다 지정한다. 예시의 `80`은 기본값이 아니다.
  ```bash
  ~/.agents/bin/flow-review fit <run> --size 1080x1920 --label c02_1 --crop-bottom 80
  ```
- 결과는 `final_<WxH>_bottom<PX>/`에 따로 쓰며, 원본이나 기존 결과를 덮어쓰지 않는다. 하단을 자른 뒤 지정 규격으로 중앙 크롭·다운스케일한다. 픽셀이 부족하면 확대하지 않고 실패한다. 최종본에서 표시 잔여, 인물·핵심 요소 잘림, 구도 변화를 확인하고 통과한 컷만 사용한다. 실패하면 원본을 유지하거나 다른 컷을 고른다. 비가시 SynthID는 별도로 탐지하거나 제거하지 않는다.
