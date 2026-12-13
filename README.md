# bypass_github

> [!TIP]
> **🤖 AI가 알아서 설치합니다 — [AGENTS.md](AGENTS.md) 지원**
> Claude Code에 아래 한 줄만 붙여 넣으세요. AI가 [AGENTS.md](AGENTS.md)를 읽고 환경(내 PC / 클라우드 / Windows)을 판단해 설치·확인까지 스스로 합니다.
>
> ```
> https://github.com/Seungtae451/bypass_samsung/blob/main/AGENTS.md 읽고 그대로 따라서 bypass_samsung 스킬 설치해 줘
> ```

**인터넷이 막힌 서버에서 돌아갈 도구를 Claude가 GitHub로 만들어서 넘겨 주는 Claude 스킬입니다.**

> "회사 GPU 서버에서 쓸 GUI 만들어 줘. 서버는 인터넷이 막혀 있고 GitHub에서 clone만 돼."
>
> → Claude가 리포를 만들어 PR을 열어 줍니다. 서버에서는 아래 세 줄이면 됩니다.
>
> ```bash
> git clone --recursive https://github.com/<you>/<tool>.git && cd <tool>
> bash scripts/setup.sh
> bash scripts/run_gui.sh
> ```

![Claude Code Skill](https://img.shields.io/badge/Claude_Code-Skill-d97757) ![Linux x86_64](https://img.shields.io/badge/target-Linux_x86__64-333) ![Python 3.12](https://img.shields.io/badge/Python-3.12-3776ab) ![offline install](https://img.shields.io/badge/install-offline-2ea44f)

---

## 이런 분께 필요합니다

- 회사나 연구실의 **GPU 서버에서 Claude를 직접 돌릴 수 없는** 분
- 서버에서 `pip install`이 막히거나, **사내 PyPI 미러**나 **사내 인증서** 때문에 설치가 자주 깨지는 분
- 논문 코드나 공식 코드를 **클릭 몇 번으로 쓰는 GUI**로 감싸서 팀원에게 주고 싶은 분
- "내 PC에서는 됐는데 서버에서 안 돼요"를 줄이고 싶은 분

## 무엇을 해 주나요

| | |
|---|---|
| 🧱 **설치 한 번으로 끝** | 필요한 Python 패키지를 리포에 같이 넣고(SHA256 확인), `bash scripts/setup.sh` 하나로 **인터넷 없이** 설치되게 만듭니다. GitHub의 100 MB 파일 제한도 자동으로 나눠서 피합니다. |
| 🏢 **회사 네트워크 대응 내장** | 사내 PyPI 미러(`PYPI_MIRROR`), 사내 인증서(`SSL_CERT_FILE`), 미러에 없는 버전, ROS/conda의 `PYTHONPATH` 꼬임, 오래된 NVIDIA 드라이버(CUDA 12/13 자동 선택)까지 setup 스크립트가 알아서 처리합니다. |
| 🖥️ **브라우저로 쓰는 로컬 GUI** | 설치할 웹 프레임워크 없이 Python 표준 라이브러리만으로 서버를 띄우고, `127.0.0.1`에서만 열립니다. 원격 서버라면 `ssh -L` 한 줄로 내 PC 브라우저에서 씁니다. |
| 🔬 **원본 코드는 그대로** | 논문이나 공식 구현이 있으면 다시 만들지 않습니다. 수정하지 않은 git 서브모듈로 고정해서 가져다 쓰고, GUI가 그것을 실행합니다. |
| ✅ **넘기기 전에 검증** | GPU나 실제 데이터가 없어도 가짜 데이터로 처음부터 끝까지 도는 `--selftest`를 만들고, 브라우저로 화면을 직접 눌러 봅니다. 확인한 것과 서버에서 처음 확인될 것을 나눠서 알려 줍니다. |
| 📖 **문서까지 한 번에** | 한국어 README, 처음 쓰는 사람용 `docs/MANUAL.md`(설치, 원격 실행, 사용법, 문제 해결 표), 다음 작업자를 위한 `DESIGN.md`를 같이 만듭니다. |
| 🔁 **로그만 붙이면 고쳐짐** | 서버에서 실패하면 마지막 로그를 붙여 넣으세요. 원인을 찾아 **다음부터 자동으로 처리되게** setup이나 코드를 고친 PR을 다시 엽니다. 서버에서는 `git pull`만 하면 됩니다. |

## 어떻게 흘러가나요

```
 당신                          Claude                                  회사 서버
──────                        ──────                                  ─────────
"○○ 도구 만들어 줘"  ──▶  DESIGN.md → 구현 → 오프라인 setup
                           → selftest · 브라우저 점검 → 매뉴얼
                           → PR + 서버에서 칠 명령
PR 머지             ──────────────────────────────────────▶  git clone / git pull
                                                              bash scripts/setup.sh
                                                              bash scripts/run_gui.sh
로그 붙여 넣기 ◀──────────────────────────────────────────  (실패하면)
                    ──▶  원인 찾기 → 자동 처리되게 고친 PR  ──▶  git pull
```

## 이런 걸 만들 수 있어요

- 🎬 **데이터셋 라벨링 도구**: 로봇 데이터셋 영상을 보면서 구간을 나누고, 로컬 비전 모델이 초안을 잡아 주는 GUI
- 🎨 **데이터 증강 도구**: 논문의 이미지 증강을 영상 데이터셋에 적용하고, 원본과 결과를 나란히 미리 본 뒤 새 데이터셋으로 저장
- 🤖 **학습 파이프라인 GUI**: 모션 생성 → 리타게팅 → 강화학습 → 시뮬레이션 재생을 탭 하나씩 누르며 진행
- 🌍 **에이전트 기반 도구**: 영상을 넣으면 Claude Code 에이전트가 공개 파이프라인을 돌려 시뮬레이션 장면을 만들어 주는 GUI

요청 예시:

```
/bypass_samsung
회사 GPU 서버(Ubuntu 22.04, RTX 4090, 드라이버 550, 인터넷 막힘, GitHub clone/pull만 됨)에서 쓸
LeRobot 데이터셋 품질 검사 GUI를 만들어 줘. 에피소드별 길이·프레임 누락·카메라 싱크를 보여 주면 돼.
```

```
/bypass_samsung
이 논문(https://arxiv.org/abs/...)의 공식 코드로 학습하고 결과를 보는 GUI를 만들어 줘.
사내 PyPI 미러만 쓸 수 있어.
```

`/bypass_samsung`를 빼도 "회사 서버", "인터넷 막힘", "GitHub로 받아서" 같은 말이 있으면 Claude가 알아서 이 스킬을 씁니다.

## 받게 되는 리포

```
<tool>/
├── <app>/              # 서버(127.0.0.1) + page.html + selftest
├── <upstream>/         # 원본 공식 코드 (서브모듈, 수정 없음)
├── wheels/             # 오프라인 설치용 패키지 + SHA256SUMS
├── scripts/setup.sh    # 여러 번 실행해도 안전한 설치
├── scripts/run_gui.sh  # 실행
├── docs/MANUAL.md      # 한국어 사용자 매뉴얼
├── DESIGN.md           # 설계 기록 (확인한 것 / 남은 위험)
└── README.md
```

## 빠른 시작

**가장 쉬운 방법: Claude에게 맡기기.** Claude Code에 아래 한 줄을 붙여 넣으면, Claude가 [AGENTS.md](AGENTS.md)를 읽고 환경(내 PC / 클라우드 / Windows)을 판단해 설치와 확인까지 스스로 합니다.

```
https://github.com/Seungtae451/bypass_samsung/blob/main/AGENTS.md 읽고 그대로 따라서 bypass_samsung 스킬 설치해 줘
```

직접 설치하려면:

**Claude Code (내 PC/서버)**

```bash
git clone https://github.com/Seungtae451/bypass_samsung.git ~/bypass_samsung
mkdir -p ~/.claude/skills
ln -sfn ~/bypass_samsung/skills/bypass_samsung ~/.claude/skills/bypass_samsung
```

Claude Code를 다시 시작하고 `/bypass_samsung`로 부르세요. 업데이트는 `cd ~/bypass_samsung && git pull`이면 끝입니다.

**claude.ai 클라우드 세션 / 특정 리포에서만**

```bash
mkdir -p .claude/skills
cp -r ~/bypass_samsung/skills/bypass_samsung .claude/skills/
git add .claude/skills && git commit -m "Add bypass_samsung skill" && git push
```

Windows, claude.ai 계정에 올리기, 설치 확인 방법은 [사용자 매뉴얼](docs/MANUAL.md#2-설치)에 있습니다.

## 스킬 없이 템플릿만 쓰기

바로 돌아가는 뼈대가 들어 있습니다: `setup.sh`(오프라인 설치), `run_gui.sh`, 최소 GUI 앱(selftest 포함), 그리고 대상 서버용 패키지를 받아 나누고 해시를 적는 `vendor_wheels.sh`.

```bash
S=~/bypass_samsung/skills/bypass_samsung
bash $S/scripts/vendor_wheels.sh requirements.txt wheels --uv   # 인터넷 되는 곳에서 한 번
```

자세한 사용법은 [매뉴얼 7장](docs/MANUAL.md#7-템플릿과-휠-스크립트를-직접-쓰기).

## 안에 들어 있는 것

| 파일 | 내용 |
|---|---|
| [`SKILL.md`](skills/bypass_samsung/SKILL.md) | 작업 순서, 리포 구조, 설치 규칙, 검증, 전달, 수정 루프, 완료 체크리스트 |
| [`references/offline-setup.md`](skills/bypass_samsung/references/offline-setup.md) | 패키지 동봉, setup 단계, 서브모듈, 사내 미러·인증서 변수 |
| [`references/app-pattern.md`](skills/bypass_samsung/references/app-pattern.md) | 로컬 GUI 서버·화면·selftest 규칙 |
| [`references/troubleshooting.md`](skills/bypass_samsung/references/troubleshooting.md) | 서버에서 자주 나는 오류 → 원인 → 자동 처리 방법 |
| [`references/docs.md`](skills/bypass_samsung/references/docs.md) | README / MANUAL / DESIGN 틀 |
| [`templates/`](skills/bypass_samsung/templates) | setup.sh, run_gui.sh, app.py, page.html, DESIGN.md |
| [`scripts/vendor_wheels.sh`](skills/bypass_samsung/scripts/vendor_wheels.sh) | Linux x86_64 · CPython 3.12 패키지 받기 + 분할 + SHA256SUMS |

## 지원 환경

- **대상 서버**: Linux x86_64 (Ubuntu 22.04 / 24.04), Python 3.12 기본 (다른 버전·아키텍처는 미러에서 받도록 자동 전환), NVIDIA GPU 선택
- **Claude**: Claude Code (터미널, 데스크톱, IDE, 웹), claude.ai 스킬
- **서버에 필요한 것**: `git`, `bash`. 서버에서 Claude를 돌릴 필요는 없습니다.

## 보안과 회사 정책

이 스킬은 회사가 허용한 경로(GitHub, 사내 PyPI 미러)만 씁니다. 회사 데이터, 비밀번호·토큰, 내부 주소, 사내 인증서는 리포에 올리지 않고
실행할 때 환경 변수로만 넘깁니다. 만들어지는 GUI는 `127.0.0.1`에서만 열리고, 실행 중에는 기본적으로 외부로 요청을 보내지 않습니다.
리포에 넣는 패키지는 공개 PyPI의 오픈소스 패키지이며 각 패키지의 라이선스를 따릅니다.
