# bypass_samsung 스킬 사용자 매뉴얼

회사 GPU 서버처럼 Claude가 직접 들어갈 수 없는 Linux 환경에서 쓸 도구를 만들 때, Claude가 항상 같은 방식으로 일하게 해 주는 스킬입니다.
Claude가 GitHub 리포에 구현하고 PR을 열면, 사용자는 회사에서 허용된 `git clone` / `git pull`로 받아 `bash scripts/setup.sh`, `bash scripts/run_gui.sh`로 실행합니다.

---

## 목차

1. [한눈에 보기](#1-한눈에-보기)
2. [설치](#2-설치)
3. [설치 확인](#3-설치-확인)
4. [쓰는 법](#4-쓰는-법)
5. [회사 머신에서 할 일](#5-회사-머신에서-할-일)
6. [문제가 생겼을 때 Claude에게 넘기는 법](#6-문제가-생겼을-때-claude에게-넘기는-법)
7. [템플릿과 휠 스크립트를 직접 쓰기](#7-템플릿과-휠-스크립트를-직접-쓰기)
8. [스킬 업데이트](#8-스킬-업데이트)
9. [자주 묻는 질문](#9-자주-묻는-질문)

---

## 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 스킬 이름 | `bypass_samsung` (`/bypass_samsung`로 직접 부를 수 있음) |
| 위치 | 이 리포의 `skills/bypass_samsung/` |
| 언제 쓰이나 | "회사 서버에서 쓸 ○○ GUI를 만들어 줘" 같이 제한된 Linux 머신용 도구를 만들 때. Claude가 내용을 보고 알아서 고르거나, 직접 부르면 됨 |
| Claude가 하는 일 | DESIGN.md → 구현 → 오프라인 설치 스크립트 → selftest·브라우저 점검 → 한국어 매뉴얼 → PR → 회사 머신에서 칠 명령 안내 |
| 사용자가 하는 일 | PR 머지 → 회사 머신에서 `git clone`/`git pull` + `bash scripts/setup.sh` → 실패하면 로그 붙여 주기 |
| 지켜지는 것 | 회사가 허용한 경로(GitHub, 사내 PyPI 미러)만 사용. 회사 데이터·비밀번호·토큰·내부 주소·사내 인증서는 리포에 올리지 않고 실행할 때 환경 변수로만 넘김 |

---

## 2. 설치

> **Claude에게 맡기기 (권장)**: Claude Code에 아래 한 줄을 붙여 넣으세요. Claude가 [AGENTS.md](../AGENTS.md)를 읽고 아래 2.1~2.3 중 맞는 방법을 골라 설치하고 확인한 뒤 결과를 알려 줍니다.
>
> ```
> https://github.com/Seungtae451/bypass_samsung/blob/main/AGENTS.md 읽고 그대로 따라서 bypass_samsung 스킬 설치해 줘
> ```
>
> 만들 도구까지 같이 적으면 설치 후 바로 작업을 시작합니다: `... 설치하고, 회사 GPU 서버에서 쓸 ○○ GUI 만들어 줘`

직접 설치할 때는 어디서 Claude를 쓰는지에 따라 넣는 곳이 다릅니다.

| 어디서 쓰나 | 넣는 곳 | 아래 절 |
|---|---|---|
| 내 PC/서버의 Claude Code (터미널, 데스크톱 앱, IDE) | `~/.claude/skills/` (모든 프로젝트) | 2.1 |
| 특정 리포에서만, 또는 claude.ai 클라우드 세션·프로젝트 스레드 | 그 리포의 `.claude/skills/` (커밋) | 2.2 |
| claude.ai 계정 전체 (웹, 클라우드 세션, 로그인한 터미널) | claude.ai 설정의 Skills | 2.3 |

> 참고: `~/.claude/skills/`(개인 스킬)는 그 머신의 Claude Code에서만 읽힙니다. claude.ai 클라우드 세션이나 프로젝트 스레드에서 쓰려면 2.2나 2.3을 하세요.

### 2.1 내 PC/서버의 Claude Code (권장: 링크로 설치)

리포를 받아 두고 링크를 걸면, 나중에 `git pull`만 해도 스킬이 최신으로 바뀝니다.

```bash
git clone https://github.com/Seungtae451/bypass_samsung.git ~/bypass_samsung
mkdir -p ~/.claude/skills
ln -sfn ~/bypass_samsung/skills/bypass_samsung ~/.claude/skills/bypass_samsung
```

링크 대신 복사하려면:

```bash
mkdir -p ~/.claude/skills
cp -r ~/bypass_samsung/skills/bypass_samsung ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/Seungtae451/bypass_samsung.git $HOME\bypass_samsung
New-Item -ItemType Directory -Force $HOME\.claude\skills | Out-Null
Copy-Item -Recurse -Force $HOME\bypass_samsung\skills\bypass_samsung $HOME\.claude\skills\
```

이미 켜져 있는 Claude Code 세션은 새로 시작해야 스킬이 보일 수 있습니다.

### 2.2 특정 리포에 넣기 (클라우드 세션·프로젝트 스레드에서도 쓰임)

새 프로젝트 리포 안에서:

```bash
git clone https://github.com/Seungtae451/bypass_samsung.git /tmp/bypass_samsung
mkdir -p .claude/skills
cp -r /tmp/bypass_samsung/skills/bypass_samsung .claude/skills/
git add .claude/skills/bypass_samsung
git commit -m "Add bypass_samsung skill"
git push
```

그 리포로 시작한 Claude 세션(클라우드 포함)이 스킬을 읽습니다.

### 2.3 claude.ai 계정에 올리기

```bash
cd ~/bypass_samsung/skills
zip -r bypass_samsung.zip bypass_samsung
```

claude.ai 설정의 Skills 메뉴에서 `bypass_samsung.zip`을 올리고 켭니다.

---

## 3. 설치 확인

```bash
ls ~/.claude/skills/bypass_samsung/SKILL.md     # 2.1의 경우
```

Claude Code에서 `/` 를 치면 나오는 목록에 `bypass_samsung`가 보이면 됩니다. 또는 Claude에게 "bypass_samsung 스킬 내용 요약해 줘"라고 물어보세요.

---

## 4. 쓰는 법

### 4.1 새 도구 만들기

예시 요청:

```
/bypass_samsung
회사 GPU 서버(Ubuntu 22.04, RTX 4090, 인터넷 막힘, GitHub clone/pull만 됨)에서 쓸
LeRobot 데이터셋 품질 검사 GUI를 Seungtae451/<새 리포>에 만들어 줘.
```

`/bypass_samsung`를 빼도 "회사 서버", "인터넷 막힘", "GitHub로 받아서" 같은 말이 있으면 Claude가 스킬을 고릅니다.

요청에 넣으면 좋은 것:
- 회사 머신 사양: OS 버전, GPU와 드라이버 버전(`nvidia-smi`), Python 버전
- 쓸 수 있는 것: 사내 PyPI 미러 유무, Hugging Face 접속 가능 여부
- 원본으로 쓸 논문·공식 코드 링크 (Claude는 다시 만들지 않고 서브모듈로 가져다 씁니다)
- 결과를 올릴 리포 이름 (없으면 Claude가 새로 만들 수 있게 허락)

### 4.2 Claude가 주는 것

- 리포: `DESIGN.md`, 앱 코드, `scripts/setup.sh`, `scripts/run_gui.sh`, `wheels/`, `docs/MANUAL.md`, `README.md`
- PR 링크와, 회사 머신에서 그대로 칠 명령
- DESIGN.md의 "Verified here"(Claude 쪽에서 확인한 것)와 "Open risks"(회사 머신에서 처음 확인될 것)

### 4.3 기존 프로젝트에 쓰기

"Image_Augmentation_GUI에 ○○ 기능 추가해 줘"처럼 요청해도 같은 규칙(오프라인 설치 유지, selftest, 매뉴얼 갱신, 작은 PR)으로 작업합니다.

---

## 5. 회사 머신에서 할 일

PR을 머지한 뒤:

```bash
# 처음
git clone --recursive https://github.com/Seungtae451/<Project>.git
cd <Project>
bash scripts/setup.sh
bash scripts/run_gui.sh

# 업데이트
git pull && git submodule update --init --recursive
bash scripts/setup.sh        # 의존성이 바뀌었을 때만 필요, 여러 번 실행해도 됨
```

회사 네트워크 상황에 맞춰 붙이는 변수:

| 상황 | 명령 |
|---|---|
| 사내 PyPI 미러 사용 | `PYPI_MIRROR=https://<미러>/.../simple bash scripts/setup.sh` |
| `invalid peer certificate` | `SSL_CERT_FILE=/path/ca-bundle.pem bash scripts/setup.sh` (또는 사내 CA를 시스템에 등록) |
| Python 3.12 다운로드가 막힘 | `sudo apt-get install -y python3.12` 또는 `UV_PYTHON_INSTALL_MIRROR=<미러>` |
| GPU 부분 생략 | `SKIP_TORCH=1 bash scripts/setup.sh` |

원격 서버에서 실행하고 내 PC 브라우저로 보기:

```bash
# 내 PC에서
ssh -N -L <port>:127.0.0.1:<port> <user>@<server>
# 그 다음 브라우저로 http://localhost:<port>/
```

MobaXterm이면 **Tunneling → New SSH tunnel → Local port forwarding**에서 Forwarded port = `<port>`, SSH server = 서버 주소,
**Remote server = `localhost`** (서버 입장에서 본 위치), Remote port = `<port>`로 넣고 ▶를 누릅니다.
칸별 설명은 [troubleshooting.md "원격 접속"](../skills/bypass_samsung/references/troubleshooting.md#원격-접속-mobaxterm-터널-windows-사용자가-가장-많이-막힌-부분)에 있습니다.

머지 전에 PR 브랜치를 회사 머신에서 먼저 시험하려면:

```bash
git fetch origin <branch> && git checkout <branch>
bash scripts/run_gui.sh          # 확인
git checkout main                # 원래대로
```

자주 막히는 것:

| 증상 | 해결 |
|---|---|
| `Address already in use` | 전에 띄운 GUI가 남아 있음. `lsof -ti :<port> \| xargs kill -9` 또는 `fuser -k <port>/tcp`, 아니면 `--port <다른번호>` |
| `{"error": "Forbidden"}` | 서버 IP로 접속함. 터널을 열고 `http://localhost:<port>/`로 |
| 모델 폴더가 없음 | `pip install -U huggingface_hub` 후 `hf download <org>/<Model> --local-dir models/<Model>` |
| GPU 메모리 부족 | 매뉴얼에 적힌 메모리 옵션(예: `--examples 1`)으로 실행 |

오래 걸리는 작업은 서버에서 `tmux` 안에서 `bash scripts/run_gui.sh`를 실행하세요.

---

## 6. 문제가 생겼을 때 Claude에게 넘기는 법

1. 실패한 명령의 **마지막 수십 줄을 그대로** 복사합니다 (`bash scripts/setup.sh 2>&1 | tail -80`).
2. 같은 스레드에 붙여 넣고 "회사 머신에서 이렇게 나와"라고만 적으면 됩니다.
3. Claude가 원인을 찾아 setup.sh나 코드가 **자동으로** 처리하게 고친 PR을 엽니다. 머지 후 `git pull && bash scripts/setup.sh`.

로그를 붙일 때 사내 호스트 이름, 사용자 이름, 토큰이 보이면 지우고 붙여 주세요.
자주 나온 오류와 처리는 [troubleshooting.md](../skills/bypass_samsung/references/troubleshooting.md)에 있습니다.

---

## 7. 템플릿과 휠 스크립트를 직접 쓰기

Claude 없이 새 프로젝트 뼈대를 만들 때:

```bash
S=~/bypass_samsung/skills/bypass_samsung
mkdir -p MyTool/app_pkg MyTool/scripts && cd MyTool
cp $S/templates/app/* app_pkg/
cp $S/templates/scripts/* scripts/
cp $S/templates/DESIGN.md $S/templates/.gitignore $S/templates/.gitattributes .
printf 'numpy==2.3.5\n' > requirements.txt          # 정확한 버전으로
bash $S/scripts/vendor_wheels.sh requirements.txt wheels --uv   # 인터넷 되는 곳에서
bash scripts/setup.sh                                # selftest ok 가 나오면 성공
bash scripts/run_gui.sh                              # http://127.0.0.1:7890/
```

- `vendor_wheels.sh`는 Linux x86_64 + CPython 3.12용 휠을 받고, 95 MB 넘는 파일은 `.part00`, `.part01`로 나누고, `SHA256SUMS`를 씁니다.
  다른 Python: `--py 3.11`, 오래된 glibc: `--platform manylinux_2_17_x86_64`.
- 이름 바꿀 곳: `app_pkg/`, `app.py`의 `DEFAULT_PORT`, `setup.sh`의 `APP_MAIN`, `run_gui.sh`의 실행 경로.
- 이미 쓰는 포트: 7861 라벨링, 7862 증강, 7870 SuperMimic, 7880 Real to Sim.

---

## 8. 스킬 업데이트

```bash
cd ~/bypass_samsung && git pull
```

2.1에서 링크로 설치했다면 이것으로 끝입니다. 복사로 설치했다면 `cp -r` 명령을 다시 실행하고, 2.2는 리포에 다시 복사해 커밋, 2.3은 zip을 다시 올립니다.

스킬 내용을 바꾸고 싶으면 Claude에게 "bypass_samsung 스킬에 ○○ 규칙 추가해 줘"라고 하면 이 리포에 PR을 엽니다.

---

## 9. 자주 묻는 질문

**스킬이 안 쓰이는 것 같아요.**
요청 맨 앞에 `/bypass_samsung`를 붙이세요. 그래도 안 되면 3절로 설치 위치를 확인하고 Claude Code를 다시 시작하세요.
클라우드 세션이면 `~/.claude/skills/`가 아니라 2.2나 2.3으로 넣어야 합니다.

**회사 머신에서 Claude를 직접 돌려야 하나요?**
아니요. Claude는 GitHub 리포에서만 일하고, 회사 머신에서는 `git` 과 `bash`만 쓰면 됩니다.

**휠을 리포에 넣어도 되나요?**
공개 PyPI에 있는 오픈소스 패키지를 그대로 넣는 것이고, 각 패키지 라이선스를 따릅니다. 회사 내부 패키지나 데이터는 넣지 않습니다.

**처음 들은 설명이 틀렸던 적이 있어요.**
"공식 형식"이나 라이브러리 경고 원인처럼 버전에 따라 바뀌는 것은 Claude가 최신 소스를 확인한 뒤 답하도록 스킬에 적혀 있습니다.
그래도 이상하면 "최신 소스로 다시 확인해 줘"라고 하세요. (실제 사례: LeRobot 서브태스크 저장 방식, transformers `processor_kwargs` 경고)

**PyTorch 같은 큰 패키지는요?**
동봉하지 않습니다 (수 GB). setup.sh가 PyPI나 `PYPI_MIRROR`에서 받고, 실패해도 CPU로 동작하게 만듭니다.
