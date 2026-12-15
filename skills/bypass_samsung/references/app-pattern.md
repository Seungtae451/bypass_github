# 로컬 브라우저 GUI 패턴

네 프로젝트가 모두 같은 구조입니다. 웹 프레임워크(Flask, Gradio, Streamlit)를 쓰지 않는 이유: 설치할 것이 없고(동봉 휠이 줄어듦),
버전 문제가 없고, 오프라인에서 확실히 동작하기 때문입니다. 시작점: [../templates/app/app.py](../templates/app/app.py), [../templates/app/page.html](../templates/app/page.html).

## 서버

- `ThreadingHTTPServer(("127.0.0.1", port), Handler)`. 기본 포트는 프로젝트마다 고정, `--port`로 변경, `--no-browser`.
- 시작 시 `webbrowser.open`을 0.5초 뒤에 (원격 서버에서는 그냥 실패해도 됨) 하고, 주소를 출력: `App: http://127.0.0.1:7862/ (loopback only)`.
- 모든 요청에서 `Host` 헤더가 `127.0.0.1`/`localhost`인지 확인 (DNS rebinding 방지). 아니면 403.
- 상태를 바꾸는 요청은 `POST` + `Content-Type: application/json`만 (다른 사이트의 form POST 차단). 원시 바이트 업로드는
  커스텀 헤더(`X-<App>: 1`)를 요구해 CORS preflight가 걸리게.
- API는 `/api/<동작>`. 응답은 항상 JSON, 오류는 `{"error": "TypeName: message"}` + 400. `Cache-Control: no-store`.
- 영상/큰 파일은 Range 요청 지원 (브라우저 탐색).
- 공유 상태는 전역 dict + `threading.RLock`. GPU 작업은 별도 lock 하나로 직렬화.
- 오래 걸리는 작업: 백그라운드 스레드 + 상태 dict(`running`, `done`, `total`, `failed`, `stop`)를 `/api/<job>`으로 폴링.
  외부 프로그램은 `subprocess.Popen(..., start_new_session=True)`, stdout을 줄 단위로 로그에 쌓고, 중지는
  `os.killpg`로 SIGINT → (몇 초) SIGTERM → SIGKILL.
- `main()`에서 `signal.signal(signal.SIGINT, signal.default_int_handler)`: 백그라운드(`&`, nohup)로 띄우면 SIGINT가 무시 상태로
  상속되어 중지 버튼의 SIGINT가 듣지 않습니다 (템플릿에서 실제로 확인한 문제).

## 데이터 안전

- 원본은 읽기 전용으로 다룹니다. 바꿔야 하면: 처음 바꾸기 전에 `<data>/.<app>_backup/`에 복사, 임시 파일에 쓰고 `os.replace`.
- 결과 폴더는 `out/name.partial`에 쓰고 끝나면 rename (중간에 끊겨도 반쪽 결과가 정상처럼 보이지 않게).
- 결과를 외부 도구의 **공식 형식**(예: LeRobot parquet)으로 써야 할 때: 공식 형식이 담지 못하는 작업 정보(초안, 승인 여부, 템플릿)는
  별도 JSON 작업 파일(`meta/<app>_annotations.json`)에 두고, **승인된 것만** 공식 형식에 씁니다. 승인을 취소하면 공식 형식에서도 뺍니다.
  공식 형식 쓰기가 생기기 전에 승인한 데이터를 한 번에 옮기는 버튼(**Sync**)과 CLI(`--export`)를 같이 둡니다.
- 사용한 설정은 결과 옆에 JSON으로 기록 (`meta/augmentation.json`, `run_config.json`). 같은 seed면 같은 결과.

## 오프라인/비밀

- 파일 맨 위, 다른 import 전에 `HF_HUB_OFFLINE=1`, `TRANSFORMERS_OFFLINE=1`, `HF_DATASETS_OFFLINE=1`.
  모델은 `models/<name>/` 같은 로컬 폴더에서 `local_files_only=True`로.
- 기본 모델은 `models/<Name>/`(예: `models/Qwen3-VL-8B-Instruct`)를 먼저 찾고, 없으면 `models/` 안 첫 폴더, `--model`로 변경.
  GPU 메모리를 크게 바꾸는 옵션(few-shot 예시 수 `--examples N` 등)은 CLI로 노출하고 매뉴얼에 "메모리가 부족하면" 줄로 적습니다.
- 모델마다 chat template 인자가 다릅니다 (`enable_thinking` 등). template에 그 이름이 있을 때만 넘깁니다. 안 그러면 transformers 5.x가
  매 호출마다 `processor_kwargs` 경고를 냅니다.
- API 키가 필요한 앱(Real_to_sim)은 키를 메모리에만, "기억"을 켜면 `~/.config/<app>/key` (0600). 셸의 환경 변수가 우선.
  모든 로그 줄에서 키 문자열을 가림.

## 화면 (page.html)

- 한 파일, 외부 CDN 없음 (회사망에서 CDN이 막힘). 폰트는 시스템 폰트.
- 다크 테마, 3단 레이아웃: 왼쪽 목록(에피소드/작업), 가운데 본문(영상, 타임라인, 로그), 오른쪽 설정/결과. 위쪽 바에 상태(오프라인 표시, GPU, 포트).
- 편집 화면에 불변 조건(예: 구간 사이 빈틈 없음)이 있으면 **모든 입력 경로**(드래그, 단축키, 버튼, 숫자 입력, 삭제, AI 초안 불러오기)에서
  지킵니다. 경계를 옮기면 이웃 경계가 항상 같이 움직이고, 끄는 옵션은 두지 않습니다 (subtask_labeling_gui에서 사용자가 요구한 규칙).
- 키보드 단축키 (Space 재생, ←/→ 한 프레임, Shift로 10프레임 등)와 화면 안의 도움말.
- 버튼·오류 문구는 영어 또는 한국어 중 하나로 통일 (지금까지: 초기 프로젝트는 영어, 나중 프로젝트는 한국어). 매뉴얼은 화면 문구를 그대로 인용.

## selftest

- `--selftest`는 임시 폴더에 아주 작은 가짜 입력(예: 96x128 15fps 영상 몇 개, 가짜 LeRobot v2.1/v3 데이터셋)을 만들고
  읽기 → 처리 → 저장 → 다시 읽어 비교까지 assert. 프레임마다 밝기 패치로 번호를 새겨 디코딩된 프레임을 식별하는 식.
- 외부 도구는 가짜 실행 파일(쉘 스크립트)을 임시 PATH 앞에 둬서 명령줄, 로그 파싱, 중지, 이어서 실행을 확인.
- HTTP 핸들러도 실제 서버를 포트 0으로 띄워 몇 개 요청(Host 검사 403 포함)을 보내 확인.
- 마지막 줄 `selftest ok`. setup.sh 마지막 단계에서 실행되므로 회사 머신에서도 돈다.
