---
name: bypass_samsung
description: 회사 GPU 서버처럼 Claude가 직접 들어갈 수 없는 제한된 Linux 환경에서 쓸 도구(주로 로컬 브라우저 GUI)를, Claude가 GitHub 리포에 구현하고 사용자가 git clone/pull로 받아 실행하게 할 때 사용. 오프라인 설치(휠 동봉, SHA256), 사내 PyPI 미러·인증서 대응, 127.0.0.1 GUI, 자체 테스트, 한국어 매뉴얼, 로그 기반 수정 루프를 포함.
---

# bypass_samsung: GitHub 핸드오프 개발 워크플로우

사용자가 회사에서 쓰는 도구를 만들 때 반복해서 쓴 방식을 정리한 스킬입니다. 근거가 된 프로젝트:
`subtask_labeling_gui`, `Supermimic_GUI`, `Image_Augmentation_GUI`, `Real_to_sim`.

## 0. 전제: 두 개의 환경, 하나의 전달 경로

| | 작업 환경 (Claude) | 실행 환경 (사용자의 회사 머신) |
|---|---|---|
| 하는 일 | 코드 작성, 자체 테스트, 브라우저 점검, PR | 설치, 실제 데이터·GPU로 실행 |
| 없는 것 | GPU, 실제 데이터, 사내 네트워크 | 자유로운 인터넷 (PyPI, GitHub 릴리스, HF 등이 막히거나 느림) |
| 허용된 연결 | GitHub | GitHub `git clone`/`git pull`, (있으면) 사내 PyPI 미러 |

- **GitHub 리포가 두 환경 사이의 유일한 전달 수단**입니다. 코드, 설치 스크립트, 필요한 바이너리 휠, 문서까지 모두 리포에 담아서
  사용자가 `git clone` 한 번, `bash scripts/setup.sh` 한 번으로 끝나게 만듭니다.
- 회사가 허용한 경로만 씁니다. 회사 데이터, 비밀번호·토큰, 내부 호스트 이름, 사내 인증서 파일은 **절대 리포에 올리지 않습니다**.
  사내 미러 주소·인증서는 실행할 때 환경 변수(`PYPI_MIRROR`, `SSL_CERT_FILE`)로만 받습니다.
- Claude는 실행 환경을 볼 수 없습니다. 실행 환경에 대한 사실(카메라 키 이름, 드라이버 버전, 미러에 있는 패키지 버전)은
  추측하지 말고 DESIGN.md의 "Open risks"에 적고, 코드는 그 차이를 견디게(자동 감지, 대체 경로) 만듭니다.

## 1. 작업 순서

1. **요구 파악 → DESIGN.md 먼저.** 구현 전에 짧은 설계 문서를 씁니다 (영어, [templates/DESIGN.md](templates/DESIGN.md)).
   Intent / Source of truth / Non-goals / Decisions / Verified here / Open risks. 사용자가 고른 것은 "(user chose ...)"로 표시.
2. **다시 만들지 말고 가져다 쓰기.** 논문·공식 코드가 있으면 **수정하지 않은 git 서브모듈로 고정**하고(`.gitmodules`, 필요하면
   `shallow = true`, `ignore = dirty`) GUI는 그것을 subprocess로 부릅니다. 원본 연산·순서·기본값의 출처를 DESIGN.md에 파일 경로까지 적습니다.
   후보를 비교했다면 "Considered and not chosen"에 이유와 함께 남깁니다.
3. **표준 리포 구조로 구현** (아래 2절). 앱은 표준 라이브러리 `http.server` + `page.html` 패턴 ([references/app-pattern.md](references/app-pattern.md)).
4. **오프라인 우선 설치 스크립트** (3절, [references/offline-setup.md](references/offline-setup.md)).
5. **작업 환경에서 검증** (4절). 못 한 검증은 숨기지 말고 "Open risks"로.
6. **문서**: README.md(한국어, 짧게), docs/MANUAL.md(한국어, 처음 쓰는 사람용), DESIGN.md(영어). [references/docs.md](references/docs.md)
7. **전달**: 브랜치 → PR → 사용자가 머지 → 사용자에게 실행 명령을 그대로 복사할 수 있게 줍니다 (5절).
8. **수정 루프**: 사용자가 회사 머신에서 붙여 넣은 로그로 고치고 다시 PR (6절).

## 2. 리포 구조 (모든 프로젝트 공통)

```
<Project>/
├── <app_pkg>/
│   ├── <app>.py        # 서버 (127.0.0.1:<고유 포트>), --selftest, 필요하면 --export 같은 CLI 모드
│   ├── page.html       # 화면 (다크 테마, 3단 레이아웃: 목록 | 본문 | 설정/결과)
│   ├── selftest.py     # 가짜 데이터·가짜 외부 도구로 전체 동작 확인
│   └── tools/          # subprocess로 돌리는 보조 스크립트 (각 upstream venv 안에서 실행)
├── <upstream>/         # [submodule] 수정하지 않은 공식 코드, 커밋 고정
├── wheels/             # 동봉 휠 + SHA256SUMS (+ tools/uv-*.whl, extra/, 100MB 넘는 건 .partNN)
├── scripts/setup.sh    # 한 번 설치, 여러 번 실행해도 안전
├── scripts/run_gui.sh  # 실행 (인자는 그대로 전달)
├── requirements.txt    # 정확한 버전 고정, wheels/ 와 일치
├── docs/MANUAL.md      # 한국어 사용자 매뉴얼
├── DESIGN.md           # 영어 설계 기록
├── README.md           # 한국어 소개 + 설치/실행 3줄
└── .gitignore          # .venv/ .tools/ __pycache__/ 결과 폴더 runs/ 등
```

포트는 프로젝트마다 다르게 고정합니다 (지금까지: 7861 라벨링, 7862 증강, 7870 SuperMimic, 7880 Real to Sim).
새 프로젝트는 겹치지 않는 번호를 고르고 README에 적습니다.

시작할 때 [templates/](templates/)를 복사해서 이름만 바꿔 쓰면 됩니다:
`templates/scripts/setup.sh`, `templates/scripts/run_gui.sh`, `templates/app/app.py`, `templates/app/page.html`, `templates/DESIGN.md`.

## 3. 설치 스크립트 규칙 (scripts/setup.sh)

자세한 내용과 이유는 [references/offline-setup.md](references/offline-setup.md). 핵심:

- `set -euo pipefail`, 리포 루트로 `cd`, `say`/`die` 함수, **여러 번 실행해도 안전**.
- **휠 동봉**: Linux x86_64 + Python 3.12 기준 필요한 휠을 `wheels/`에 넣고 `uv pip install --offline --no-index --find-links wheels`.
  만들기는 [scripts/vendor_wheels.sh](scripts/vendor_wheels.sh) (다운로드 → 100MB 넘으면 분할 → SHA256SUMS).
- **SHA256 확인**을 맨 먼저. 실패하면 "클론이 끊김, `git pull` 하세요". git-lfs에 의존하지 않습니다.
- **uv도 동봉** (`wheels/tools/uv-*.whl`), 없으면 python3 `zipfile` 또는 `unzip`으로 `.tools/bin/uv`에 풉니다.
- **네트워크가 필요한 것은 최소화하고 끌 수 있게**: `PYPI_MIRROR`, `SSL_CERT_FILE`, `UV_SYSTEM_CERTS=true`,
  `UV_PYTHON_INSTALL_MIRROR`, `PYTHON=/path/to/python3`, `SKIP_<무거운것>=1`.
- 사내 미러에 고정 버전이 없을 때를 대비해 `relax_pins.py` 패턴 (Supermimic_GUI): 없는 버전만 "그 이하 최신"으로 바꾸고 목록을 출력.
  미러에 없는 작은 순수 파이썬 휠은 `wheels/extra/`에.
- ROS/conda의 `PYTHONPATH`/`PYTHONHOME`은 setup과 run 모두에서 무시 (`<APP>_KEEP_PYTHONPATH=1`로만 유지).
- GPU: `nvidia-smi` 드라이버 주 버전으로 CUDA 빌드 자동 선택 (580 미만 → cu12, `torch==2.10.0`; 이상 → cu13 최신). 시스템 CUDA·드라이버는 건드리지 않고
  venv 안에만. 선택 결과를 `.venv/.cuda_flavor`에 기록해 바뀌면 다시 만듭니다. GPU가 없거나 설치가 실패해도 CPU로 동작하게.
- 끝에 **점검**(import, 버전, GPU 인식)과 **selftest**를 돌리고 `Done. Start the GUI with: bash scripts/run_gui.sh`로 끝냅니다.
- 오류 메시지에는 **바로 실행할 수 있는 해결 명령**을 넣습니다 (`sudo apt-get install -y python3.12`, `PYPI_MIRROR=... bash scripts/setup.sh` 등).

## 4. 작업 환경에서 검증하기

작업 환경에는 GPU·실제 데이터·사내망이 없으므로:

- `--selftest`: 아주 작은 **가짜 데이터**를 임시 폴더에 만들어 읽기 → 처리 → 저장 → 결과 비교까지 전부 확인. setup.sh 마지막에도 실행.
  외부 프로그램(claude, uv, ffmpeg, 학습 스크립트)은 **가짜 실행 파일**을 PATH 앞에 두고 명령줄·로그 파싱·중지를 확인합니다.
- `bash scripts/setup.sh`를 작업 환경에서 실제로 끝까지 돌려 봅니다 (가능한 범위까지). 동봉 휠만으로 오프라인 설치가 되는지
  `--offline`으로 확인.
- 화면은 Playwright로 열어 주요 흐름을 클릭해 보고 콘솔 오류가 없는지 확인, 스크린샷은 `docs/screen.png`로 README에.
- **외부 형식·API는 최신 소스로 확인.** "공식 형식", 라이브러리 경고의 원인처럼 버전에 따라 바뀌는 것은 기억이나 요약 문서로 답하지 말고
  최신 릴리스 소스(또는 설치된 패키지 소스)를 읽어 확인합니다. 저장 결과는 그 라이브러리의 로더로 **다시 읽어** 왕복 확인합니다
  (예: 합성 `LeRobotDataset`에 쓰고 `LeRobotDataset`으로 읽어 경계 양쪽 프레임의 값 확인).
- Claude 쪽에서 막히는 것(Hugging Face 접속 불가, `download.pytorch.org` 차단, Playwright Chromium의 H.264 미지원)과 우회법은
  [references/troubleshooting.md](references/troubleshooting.md) "Claude 작업 환경에서 막힌 것"에 있습니다.
- 결과를 DESIGN.md "Verified here"에 적고, 못 한 것(실제 GPU, 실제 데이터, 사내 미러)은 "Open risks"에 적습니다.
  **확인하지 않은 것을 됐다고 말하지 않습니다.**

## 5. 전달 (GitHub)

- 작업 브랜치에서 커밋 → 푸시 → PR. **PR 하나 = 사용자가 체감하는 변경 하나** (기능 하나, 수정 하나, 매뉴얼 하나).
- PR 설명과 사용자 답장에 회사 머신에서 칠 명령을 그대로 줍니다:

  ```bash
  # 처음
  git clone --recursive https://github.com/<owner>/<Project>.git && cd <Project>
  bash scripts/setup.sh
  bash scripts/run_gui.sh
  # 업데이트 (PR 머지 후)
  git pull && git submodule update --init --recursive
  bash scripts/setup.sh      # 의존성이 바뀌었을 때만, 여러 번 실행해도 됨
  ```
- 실제 GPU·데이터로만 확인할 수 있는 변경은 **머지 전에 회사 머신에서 PR 브랜치를 시험**하게 명령을 줍니다:

  ```bash
  git fetch origin <branch> && git checkout <branch>
  bash scripts/run_gui.sh ...          # 확인
  git checkout main                    # 원래대로
  ```
  사용자가 PR 브랜치에서 계속 작업 중이면, 다음 기능은 그 브랜치를 먼저 main에 머지한 뒤 main에서 시작합니다.
- 원격 GPU 서버에서 실행하고 내 PC 브라우저로 볼 때: `ssh -N -L <port>:127.0.0.1:<port> <user>@<server>` 후 `http://localhost:<port>/`.
  Windows 사용자는 대부분 MobaXterm을 쓰므로 매뉴얼에 칸별 표를 넣습니다 ([references/troubleshooting.md](references/troubleshooting.md) "원격 접속").
  오래 걸리는 작업은 `tmux` 안에서 `run_gui.sh`를 실행하라고 안내.
- 모델 가중치처럼 리포에 넣지 않는 것은 받는 명령을 매뉴얼에 그대로 적습니다
  (예: `hf download Qwen/Qwen3-VL-8B-Instruct --local-dir models/Qwen3-VL-8B-Instruct`, 약 17GB). 앱은 그 폴더를 기본값으로 찾습니다.
- GitHub 파일 한도: 파일 하나 100MB 미만. 큰 휠은 `.part00`, `.part01`로 나누고 setup.sh가 합친 뒤 SHA256 확인.
  수 GB짜리(PyTorch, 모델 가중치)는 동봉하지 않고 미러/허용된 다운로드로 받게 하고, 없으면 그 기능만 꺼지게.

## 6. 수정 루프 (회사 머신 로그 → 고침)

1. 사용자에게 **마지막 수십 줄 로그를 그대로** 붙여 달라고 합니다 (매뉴얼 설치 절에도 적어 둠).
2. 로그에서 원인을 찾습니다. 경고·오류 문구는 먼저 설치된 라이브러리 소스에서 검색해 어디서 왜 나오는지 확인하고, 짐작으로 설명하지 않습니다.
   짐작으로 답했다가 틀렸으면 다음 답장에서 틀린 부분을 분명히 고칩니다. 자주 나온 것은 [references/troubleshooting.md](references/troubleshooting.md)에 표로 있습니다
   (인증서, 미러에 없는 버전, PYTHONPATH 오염, 드라이버 < 580, Python 다운로드 차단, 클론 끊김).
3. 고치는 방법은 **사용자 쪽 수동 작업이 아니라 setup.sh/코드가 자동으로 처리**하게 하는 쪽을 우선합니다.
   그 다음 매뉴얼의 문제 해결 표에 한 줄 추가.
4. 새 PR → 사용자에게 `git pull && bash scripts/setup.sh`.
5. 고친 것이 틀렸으면 바로 되돌리는 PR을 엽니다 (예: Supermimic_GUI의 "Revert PR 7"). 되돌림도 평범한 변경입니다.

## 7. 공통 앱 규칙 (요약, 자세히는 references/app-pattern.md)

- 서버는 `127.0.0.1`에만 바인딩, `Host` 헤더 검사(DNS rebinding 방지), 상태를 바꾸는 요청은 JSON POST만.
- 실행 중 네트워크 접근 없음이 기본: `HF_HUB_OFFLINE=1`, `TRANSFORMERS_OFFLINE=1`을 import 전에, 모델은 로컬 폴더에서만.
  네트워크가 꼭 필요한 기능(API 키 사용 등)은 명시적으로 켜고, 키는 메모리 또는 `~/.config/<app>/` 0600, 로그에서 가림.
- 원본 데이터 보호: 원본은 읽기만, 바꿀 때는 임시 파일 → `os.replace`, 처음 고치기 전에 백업, 결과는 `name.partial` → 완료 후 rename.
- 무거운 작업은 subprocess, 줄 단위 로그, 중지는 프로세스 그룹에 SIGINT → SIGTERM → SIGKILL.
- 화면·오류 메시지는 영어, 문서는 한국어 (매뉴얼에서 화면 이름을 `굵게` 그대로 인용).

## 8. 완료 체크리스트

- [ ] DESIGN.md: Intent, Source of truth, Decisions, Verified here, Open risks
- [ ] `git clone` → `bash scripts/setup.sh` → `bash scripts/run_gui.sh` 세 줄로 끝남
- [ ] 동봉 휠 SHA256SUMS 통과, 100MB 넘는 파일 없음, 비밀·회사 데이터 없음
- [ ] `PYPI_MIRROR`, `SSL_CERT_FILE`, `PYTHON`, `SKIP_*` 동작, PYTHONPATH 무시
- [ ] `--selftest` 통과 (setup.sh 끝에서도 실행)
- [ ] 브라우저 점검(콘솔 오류 없음), README 스크린샷
- [ ] README(한국어) + docs/MANUAL.md(한국어: 설치, 원격 실행, 사용법, 문제 해결 표, FAQ)
- [ ] PR 설명에 회사 머신에서 칠 명령
