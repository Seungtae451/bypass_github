# 회사 머신에서 자주 나온 오류와 처리

사용자가 붙여 넣은 로그를 이 표와 먼저 대조합니다. 처리 방법은 가능하면 setup.sh/코드에 넣어 **다음부터 자동으로** 되게 하고,
사용자 매뉴얼의 문제 해결 표에도 한 줄 추가합니다.

| 로그에 보이는 것 | 원인 | 코드/스크립트에서 할 일 | 사용자에게 줄 명령 |
|---|---|---|---|
| `invalid peer certificate`, `CERTIFICATE_VERIFY_FAILED`, `UnknownIssuer` | 사내 TLS 검사 프록시 인증서 | `UV_SYSTEM_CERTS=true` (uv<0.9: `UV_NATIVE_TLS=1`), `SSL_CERT_FILE` 지원, 시계 확인 안내 | `sudo cp <사내CA>.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates` 또는 `SSL_CERT_FILE=... bash scripts/setup.sh`, `date` 확인 |
| `No solution found ... there is no version of X==Y` | 사내 미러가 PyPI보다 뒤처짐/필터 | `relax_pins.py`로 없는 핀만 `<=`로 완화하고 목록 출력. 작은 순수 파이썬 휠은 `wheels/extra/`에 동봉 | `PYPI_MIRROR=... bash scripts/setup.sh` |
| `setuptools >= 77.0.0 requires packaging >= 24.2`, 엉뚱한 패키지 버전이 import 됨 | ROS/conda의 `PYTHONPATH`가 venv/빌드에 섞임 | setup.sh와 run_gui.sh에서 `unset PYTHONPATH PYTHONHOME`, `unset PIP_NO_BUILD_ISOLATION UV_NO_BUILD_ISOLATION`, 빌드 constraints | `unset PYTHONPATH` 후 재실행 |
| `CUDA driver version is insufficient`, torch가 GPU를 못 봄 (드라이버 < 580) | 최신 torch/warp는 CUDA 13 빌드 | `nvidia-smi` 드라이버 주 버전 < 580 → cu12 (`torch==2.10.0`, warp `+cu12`), venv에만 설치, `.cuda_flavor` 기록 | `<APP>_CUDA=cu12 bash scripts/setup.sh` |
| `Could not get Python 3.12`, GitHub 릴리스 다운로드 실패 | uv가 python-build-standalone을 GitHub에서 받는데 막힘 | 시스템 python3.12 우선 사용, `PYTHON=` 지원, 실패 메시지에 apt/deadsnakes/미러 명령 | `sudo apt-get install -y python3.12` 또는 `UV_PYTHON_INSTALL_MIRROR=...` |
| `sha256sum: WARNING: ... did NOT match`, `wheels/ is incomplete` | 클론/풀이 중간에 끊김, `.part` 누락 | 시작할 때 SHA256 확인, 실패 메시지에 `git pull` | `git pull && bash scripts/setup.sh` |
| `pypi.nvidia.com` 등 특정 호스트 접속 실패 | 그 호스트가 허용 목록에 없음 | 그 휠을 `wheels/`에 동봉 (100MB 넘으면 분할) | 없음 (자동) |
| `git-lfs is missing`, LFS 파일이 포인터 텍스트로 남음 | upstream이 LFS 사용 | setup.sh에서 `git lfs install --skip-repo` + `git -C <sub> lfs pull`, 없으면 apt 명령 안내. 우리 파일은 LFS 안 씀 | `sudo apt-get install -y git-lfs` |
| GUI 페이지가 안 열림 (원격 서버) | 서버는 127.0.0.1에만 열림 | README/매뉴얼에 ssh 터널과 MobaXterm 터널 표 (아래 "원격 접속") | `ssh -N -L <port>:127.0.0.1:<port> <user>@<server>` |
| `{"error": "Forbidden"}` | 서버 IP·호스트 이름으로 접속해 `Host` 검사에 걸림 | 정상 동작. 매뉴얼에 이유를 적음 | 터널을 열고 `http://localhost:<port>/` |
| `Address already in use` (`Errno 98`, macOS `Errno 48`) | 전에 띄운 GUI가 백그라운드에 남아 같은 포트를 잡고 있음 (가장 흔함) | `--port` 인자, `--port 0`(빈 포트 자동), 시작 시 주소 출력. 매뉴얼에 포트 번호를 적어 둠 | `lsof -ti :<port> \| xargs kill` (안 되면 `kill -9`), `fuser -k <port>/tcp`, `pkill -f <app>.py`, 또는 `--port <다른번호>`. 띄운 터미널이 열려 있으면 Ctrl+C |
| 미리보기 영상이 검은 화면 | 브라우저가 AV1/HEVC를 못 틀음 | 서버에서 PyAV로 디코딩해 JPEG/H.264로 보냄 | 없음 |
| `Browser cannot decode this video` | LeRobot 영상은 AV1이 많음. Firefox·오래된 Safari는 AV1, 일부 Linux Chromium 빌드는 H.264를 못 틀음 | 오류 문구에 코덱을 적고, 가능하면 서버 쪽 디코딩 대체 경로 | 최신 Google Chrome/Edge 사용 |
| `pyarrow is required to read LeRobot v3 ...` | v3 데이터셋과 parquet 쓰기에 pyarrow가 필수 | requirements.txt와 `wheels/`에 pyarrow 포함, setup 점검에서 import 확인 | `bash scripts/setup.sh` 다시 (venv가 켜졌는지 확인) |
| `[transformers] Kwargs passed to processor.__call__ have to be in 'processor_kwargs' dict, not in '**kwargs'` | 모델의 chat template이 쓰지 않는 인자(예: Qwen3-VL-8B-Instruct에 `enable_thinking=False`)를 넘김. transformers 5.x가 이를 processor 옵션으로 보고 매번 경고 | chat template에 그 인자 이름이 실제로 있을 때만 넘김 (subtask_labeling_gui PR #6). 처음엔 `fps` 같은 영상 옵션으로 짐작했다가 틀렸음: **경고 문구를 설치된 transformers 소스에서 grep해 원인부터 확인** | `git pull` |
| 모델 폴더가 없음, `config.json` 없음 | 모델 가중치는 리포에 넣지 않음 (수십 GB) | 기본 모델 폴더 `models/<Name>/`를 먼저 찾고, 없으면 `models/` 안 첫 폴더. 매뉴얼에 받는 명령을 그대로 | `pip install -U huggingface_hub` 후 `hf download <org>/<Model> --local-dir models/<Model>` (옛 이름 `huggingface-cli download`, deprecated 경고가 나면 `hf`로) |
| GPU 메모리 부족 (`CUDA out of memory`), 예시를 넣은 VLM 추론 | few-shot 예시 프레임이 prompt를 키움 (예시 1개 ≈ 2k token) | 예시 수 옵션(`--examples N`, 0이면 예시 없음)을 두고 매뉴얼에 적음 | `--examples 1` 또는 `--examples 0` |
| GUI를 끄니 작업이 멈춤 | 작업이 GUI 프로세스의 자식 | 이어서 실행 기능, 상태를 디스크에 기록 | `tmux`에서 `run_gui.sh` |
| 시스템 ffmpeg 유무로 동작이 달라짐 | 머신마다 다름 | 의존을 줄이거나(PyAV 내장 FFmpeg) 있을 때만 쓰고 대체 경로 | `sudo apt-get install -y ffmpeg` |

원인이 불분명하면 추측으로 여러 곳을 고치지 말고, 확인용 출력(버전, 경로, 설정 파일 내용: `uv.toml`, `UV_*`/`PIP_*` 환경 변수)을
setup.sh에 추가해 다음 로그에서 원인이 보이게 합니다 (Supermimic_GUI의 "Package index check" 단계).

## 원격 접속: MobaXterm 터널 (Windows 사용자가 가장 많이 막힌 부분)

GUI는 서버의 `127.0.0.1:<port>`에만 열리므로, 그 포트를 내 PC로 끌어와야 합니다. MobaXterm **Tunneling → New SSH tunnel → Local port forwarding**:

| 칸 | 넣을 값 | 의미 |
|---|---|---|
| Forwarded port | `<port>` (예: 7861) | 내 PC에서 열 포트 |
| SSH server / login / port | 서버 주소 / 사용자 / `22` | MobaXterm으로 접속하는 서버 |
| Remote server | `localhost` | **서버 입장에서 본** GUI 위치. 헷갈리기 가장 쉬운 칸 |
| Remote port | `<port>` | GUI가 실행 중인 포트 |

▶(Start) 후 내 PC 브라우저에서 `http://localhost:<port>/`. 서버 A로 접속해 서버 B에서 GUI를 띄웠다면 SSH server = A, Remote server = B의 주소.
터미널이면 `ssh -N -L <port>:localhost:<port> <user>@<server>`. GUI를 `--port`로 다른 번호에 띄웠으면 모든 칸의 번호를 같이 바꿉니다.
이 표는 각 프로젝트 매뉴얼의 "원격 서버에서 실행하고 내 PC에서 보기" 절에 그대로 넣습니다.

## Claude 작업 환경(클라우드)에서 막힌 것

회사 머신이 아니라 **Claude 쪽**에서 막혀 우회한 것들입니다 (subtask_labeling_gui 작업에서 확인).

| 막힌 것 | 우회 방법 |
|---|---|
| Hugging Face에 접속 불가 → 실제 VLM(Qwen3-VL 등)을 돌려 볼 수 없음 | selftest와 합성 데이터로 prompt 구성·파싱·저장까지 확인하고, 실제 모델 실행은 DESIGN.md "Open risks"에 적음. 사용자에게 GPU 머신에서 PR 브랜치를 시험하는 명령을 줌 (SKILL.md 5절) |
| `download.pytorch.org` 차단 → torch를 공식 인덱스에서 못 받음 | PyPI의 torch로 충분: `pip install 'lerobot[dataset]' torch` (테스트용 CPU 환경) |
| 실제 데이터셋이 없음 | 라이브러리 자체로 합성 데이터셋을 만들고(`LeRobotDataset.create`) 저장 결과를 **같은 라이브러리 로더로 다시 읽어** 확인 |
| Playwright Chromium이 H.264를 못 틀어서 영상 화면 테스트가 실패 | 브라우저 테스트용 합성 영상은 VP9(mp4 컨테이너)로 만듦 |
| "공식 형식"을 문서·기억으로 답했다가 틀림 (LeRobot의 `subtask_index` + `meta/subtasks.parquet`는 0.7.0에서 지워지는 옛 방식) | 형식·API는 **최신 릴리스 소스를 직접 읽어** 확인. LeRobot 0.7.0 공식은 `data/*.parquet`의 `language_persistent` 열 (`lerobot-annotate`와 같은 구조) |
| 경고·오류 원인을 짐작으로 설명했다가 틀림 (transformers `processor_kwargs` 경고) | 문구를 설치된 패키지 소스에서 검색해 나오는 위치와 조건을 확인한 뒤 설명·수정 |
| PR 작성자와 리뷰어가 같은 계정이라 GitHub가 리뷰 요청을 거부 | assignee만 지정하고 넘어감 (오류 아님) |
