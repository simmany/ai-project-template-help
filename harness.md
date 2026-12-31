# 하네스 설치하기 (선택)

하네스의 뜻은 [용어 정리](glossary.md#apt에서-쓰는-말)에 있습니다. 큰 일을 여러 에이전트에게 나눠 맡기고 싶을 때 씁니다. 설치하지 않아도 APT는 그대로 쓸 수 있습니다.

AI 에이전트가 설치를 맡아 이 글을 읽고 있다면, 설치는 두 번에 나눠 합니다. 첫 답에서는 업무요청서(REQ)를 기록한 뒤, 바뀔 것을 보여 주고 설치할지 묻기까지만 합니다. 사람이 그것을 보고 설치하라고 답하면, 그다음 답에서 설치합니다. 처음에 받은 "설치해 줘"는 그 답이 아닙니다. 시작하기 전에 [`.apt/tools/setup/README.md`](https://github.com/simmany/ai-project-template/blob/v1.13.1/.apt/tools/setup/README.md)의 'AI 에이전트가 실행할 때'를 끝까지 읽습니다.

APT의 `.apt/tools/setup/`에 설치 스크립트가 들어 있습니다. 쓰는 AI 에이전트에 맞는 것 하나를 골라, 계정 전체가 아니라 이 프로젝트에만 설치합니다. 원본이 첫째로 안내하는 설치(계정 전체나 플러그인)와 달리 이 프로젝트만 대상으로 합니다. Claude Code용은 원본 저장소의 스킬 폴더를 이 프로젝트에 복사하고, Codex용은 원본에 든 설치 도구(`scripts/install.py`)를 이 프로젝트를 대상으로 실행합니다. 바뀌는 파일은 아래 '알아 둘 것'에 있습니다.

| 쓰는 AI 에이전트 | 설치하는 것 | 원본 |
| --- | --- | --- |
| Claude Code | harness | [revfactory/harness](https://github.com/revfactory/harness) |
| Codex | codex-harness | [revfactory/codex-harness](https://github.com/revfactory/codex-harness) |

**Codex용은 미리보기에서도 외부 코드를 실행합니다.** 설치 도우미는 APT가 지정한 [원본 커밋](https://github.com/revfactory/codex-harness/commit/80f8217b5b6d3f220a31f05f9c0adaf09dac40f4)을 확인한 뒤, 설치에 동의하기 전에도 원본의 설치기와 검증기를 현재 권한으로 실행합니다. 기존 오류를 확인할 때는 관련 설정을 임시 폴더로 복사하고 그곳에 시험 설치하기도 합니다. 외부 코드 실행이 허용된 환경에서만 시작합니다.

준비물은 Git입니다. Codex용은 Python 3.11 이상도 있어야 합니다. 하네스를 쓰는 동안 도우미 스크립트를 `python3` 명령으로 실행하기 때문입니다(설치만은 uv로도 됩니다). Claude Code용은 Python이 없어도 설치됩니다. 무엇이 있는지는 터미널에서 `git --version`과 `python3 --version`(Windows는 `py --version`)으로 볼 수 있습니다.

## 에이전트에게 맡기기

Claude Code에서 프로젝트 폴더를 열고 아래처럼 보냅니다. Codex라면 'Claude Code용'을 'Codex용'으로 바꿉니다.

```
.apt/tools/setup의 스크립트로 이 프로젝트에 Claude Code용 하네스를 설치해 줘. 먼저 무엇이 바뀌는지 보여 주고, 내가 설치하라고 하면 설치해.
```

- 에이전트가 스크립트를 한 번 실행해, 무엇을 설치하고 어떤 파일이 바뀌는지 보여 줍니다. 이때는 아직 설치되지 않습니다. 읽어 보고 괜찮으면 "설치해"라고 답합니다.
- Codex용을 두 번에 나누어 실행할 때는 미리보기에 나온 커밋·대상 경로·예정 목록을 먼저 봅니다. 승인 뒤에만 표시된 `--yes=확인값`을 그대로 사용합니다. 이전의 `--yes`만으로는 설치되지 않습니다. 확인값 자체는 허락을 대신하지 않습니다.
- 스크립트는 GitHub에서 원본을 받아 옵니다(Codex용은 바뀔 것을 보여 주는 첫 실행에서도 받아 옵니다). GitHub 접속과 명령 실행을 허용할지는 설치할 환경과 범위를 보고 정합니다.
- 맞는 Python이 없어 uv가 Python을 내려받게 되면, 에이전트가 내려받아도 되는지 먼저 묻습니다.
- 설치 명령만 업무 에이전트에게 맡길 수도 있습니다. 그때는 맨 앞에 'AGENTS.md를 먼저 읽고,'를 붙입니다. 하네스는 설치한 뒤 Claude Code나 Codex에서 씁니다.
- 에이전트가 명령을 실행하지 못했다고 하면 아래처럼 직접 실행합니다.

## 직접 실행하기

- Mac: Finder에서 `Command+Shift+.`을 눌러 숨김 폴더를 보이게 한 뒤 `.apt/tools/setup/install-revfactory-harness.command`를 두 번 누릅니다. 터미널 창이 열리고, 바뀔 것을 보여 준 뒤 설치할지 묻습니다. `y`를 입력하고 return 키를 누릅니다.
  - macOS가 열지 못하게 막으면 시스템 설정 > 개인정보 보호 및 보안에서 '그래도 열기'를 누릅니다. 이 단추는 열기를 시도한 뒤 한 시간쯤 보입니다.
- Windows: 탐색기에서 `.apt\tools\setup\install-revfactory-harness.cmd`를 두 번 누릅니다. `.apt`가 보이지 않으면 보기 → 표시 → 숨긴 항목을 켭니다. Claude Code용은 안내가 영어로 나옵니다. 설치할지 물으면 `y`를 입력하고 Enter 키를 누릅니다. Windows에서는 아직 돌려 보지 못했습니다([검증 기록](verification.md)).
- 터미널: 이 프로젝트 폴더에서 아래 가운데 되는 것 하나를 실행합니다. 위에서부터 해 봅니다.

```
uv run .apt/tools/setup/install-revfactory-harness.py
python3 .apt/tools/setup/install-revfactory-harness.py
bash .apt/tools/setup/install-revfactory-harness.command
```

Windows에서는 `python3` 대신 `py`를 쓰고, 세 번째 줄 대신 `.apt\tools\setup\install-revfactory-harness.cmd`를 씁니다. Mac에서 `.command`를 두 번 눌러 열리지 않을 때도 세 번째 줄로 실행합니다. Codex용은 파일 이름의 `harness`를 `codex-harness`로 바꿉니다. 스크립트마다 하는 일은 [`.apt/tools/setup/README.md`](https://github.com/simmany/ai-project-template/blob/v1.13.1/.apt/tools/setup/README.md)에 있습니다.

## 설치한 뒤

- Claude Code: 프로젝트 폴더에서 Claude Code를 새로 시작하고 "하네스 구성해줘"라고 요청합니다(`/harness`로도 부릅니다). 하네스를 쓴 뒤 돌아보고 고칠 때는 `/harness-evolve`를 씁니다. 하네스를 구성하면 `.claude/agents/`와 새 스킬이 생기고, CLAUDE.md에 팀을 부르는 조건이 더해집니다. CLAUDE.md의 첫 줄 `@AGENTS.md`는 그대로 있어야 합니다.
- Codex: 프로젝트 폴더에서 새 Codex 세션을 시작하고 `$harness`를 부릅니다. Codex가 이 프로젝트를 신뢰한 상태여야 `.codex/`의 설정이 적용됩니다.

## 알아 둘 것

- Claude Code용은 `.claude/skills/` 아래에 `harness`와 `harness-evolve` 두 폴더를 만듭니다. 이미 있으면 덮어쓰지 않고 멈춥니다. `AGENTS.md`는 있고 `CLAUDE.md`가 없는 폴더에서는 `@AGENTS.md` 한 줄짜리 `CLAUDE.md`도 만듭니다(APT에는 이미 있습니다).
- Codex용은 `.agents/skills/harness/`, `.codex/agents/`의 역할 파일 다섯, `.codex/config.toml`을 만들고, AGENTS.md 끝에 영어로 된 블록을 더합니다. 블록은 `<!-- codex-harness:start -->`부터 `<!-- codex-harness:end -->`까지이고, 큰 일은 하위 에이전트에게 나눠 맡기고 중요한 대화는 `_workspace/communications/`에 남기라는 내용입니다. 설치 전에 미리보기의 대상과 목록을 확인합니다.
- APT에서는 Claude Code(`CLAUDE.md`)와 Gemini CLI(`GEMINI.md`의 가져오기)도 AGENTS.md를 불러오게 돼 있어 이 블록을 함께 읽게 됩니다. Codex를 쓰지 않는다면 Codex용은 설치하지 않습니다.
- 블록 안의 글은 고치지 않습니다. 다시 설치하면 원래 글로 돌아갑니다.
- 하네스가 설치하고 만드는 스킬은 `.claude/skills/`나 `.agents/skills/`에 놓입니다. `.apt/skills/`(APT 스킬)와는 다른 것이고, 설치 스크립트는 `.apt/`를 바꾸지 않습니다.
- 점으로 시작하는 폴더(`.apt`, `.claude`, `.agents`, `.codex`)는 숨김 폴더라 Finder에서 기본으로는 보이지 않습니다.
- 지우려면 설치된 폴더를 지웁니다. Codex용은 AGENTS.md의 블록도 지웁니다. 지울 것의 목록은 [`.apt/tools/setup/README.md`](https://github.com/simmany/ai-project-template/blob/v1.13.1/.apt/tools/setup/README.md)의 '지우는 방법'에 있습니다.

## 설치가 되지 않을 때

- 에이전트가 `.claude` 폴더에 쓰지 못해 설치하지 못했다고 합니다: Claude Code의 샌드박스가 켜져 있으면 그 폴더에 쓰지 못합니다. 위의 '직접 실행하기'대로 사람이 실행합니다.
- "Python 3.10 이상이 필요합니다"가 나옵니다: Claude Code용은 Mac의 `.command`나 Windows의 `.cmd`로 하면 Python 없이 설치됩니다.
- "Python 3.11 이상이 필요합니다"가 나옵니다: Codex용 `.py`를 3.11보다 낮은 Python으로 실행했습니다. Codex용 하네스는 쓰는 동안에도 3.11 이상의 `python3`이 있어야 합니다. 설치할지는 사람이 정합니다. 설치만은 `uv run`으로 하거나, Mac은 `.command`, Windows는 `.cmd`로 할 수 있습니다. 둘은 맞는 Python이나 uv를 찾아 실행합니다.
- "Python 3.11 이상이나 uv가 필요합니다"("Python 3.11 or later, or uv, is required")가 나옵니다: Codex용은 설치할 때 둘 중 하나가, 쓰는 동안에는 3.11 이상의 `python3`이 있어야 합니다. 설치할지는 사람이 정합니다. 방법은 그 안내 아래에 나옵니다.
- "Git이 필요합니다"("Git is required")가 나옵니다: Git을 설치한 뒤 다시 실행합니다. Windows는 Git for Windows를 설치합니다.
- "원본 다운로드에 실패했습니다"("Download failed")나 "고정한 원본을 받지 못해 중단했습니다"가 나옵니다: 인터넷 연결과 GitHub 접속을 확인한 뒤 다시 실행합니다. 프로젝트는 바뀌지 않았습니다.
- "이미 있습니다"("Already installed")가 나옵니다: 이미 설치되어 있거나, 지난번에 만들다 만 폴더가 남아 있습니다. 다시 설치하려면 그 폴더를 프로젝트 밖으로 옮긴 뒤 실행합니다. 옮긴 폴더는 직접 고친 것이 없는지 본 다음에 지웁니다.
- "설치는 되었지만"("Installed, but"), "설치 중 오류가 발생했습니다", "파일을 복사하지 못했습니다"("Could not copy the files")가 나옵니다: 파일 일부가 생겼을 수 있습니다. [`.apt/tools/setup/README.md`](https://github.com/simmany/ai-project-template/blob/v1.13.1/.apt/tools/setup/README.md)의 '지우는 방법'에 있는 목록으로 무엇이 생겼는지 확인하고, 기존 설정과 직접 수정한 파일부터 보존합니다. Claude Code용은 만들다 만 폴더가 남아 있으면 다시 실행해도 "이미 있습니다"에서 멈춥니다. 그 폴더를 프로젝트 밖으로 옮긴 뒤 다시 실행합니다. Codex용은 다음 시도 전에 달라진 부분을 확인합니다.
- Codex용에서 "지정한 원본 커밋과 일치하지 않아", "원본에 … 파일이 없어", "검증기를 정상적으로 실행하지 못했습니다"처럼 원본이나 검증을 확인하지 못했다는 말이 나옵니다: 설치하지 않고 멈춘 것입니다. 원본과 설치 도우미의 판을 확인합니다. 다른 커밋으로 임의 변경하거나 검사를 건너뛰지 않습니다.
- Codex용에서 "원본이 달라졌습니다"나 "대상 폴더 또는 미리보기 내용이 달라졌습니다"가 나옵니다: 승인할 때 본 것과 지금이 다릅니다. 옵션 없이 미리보기부터 다시 하고, 달라진 대상이나 목록을 본 뒤 다시 승인합니다.
- Codex용에서 "사전 검사에서 멈췄습니다"가 나옵니다: ERROR 줄에 나온 파일이 이미 있고 내용이 다르거나, 원래 있던 스킬·역할·설정(`.agents/skills`, `.codex`)에 원본의 검증기가 오류로 보는 것이 있습니다. 프로젝트는 바뀌지 않았습니다. 그 파일을 어떻게 할지 정한 뒤 다시 실행합니다.
- Codex용에서 "쓰는 동안의 python3"이 3.11보다 낮거나 찾지 못했다고 나옵니다: 설치는 되지만 하네스의 도우미 스크립트가 실패할 수 있습니다. `python3`이 3.11 이상을 가리키게 한 뒤 씁니다.
- 설치했는데 `.claude`나 `.agents` 폴더가 보이지 않습니다: 점으로 시작하는 폴더는 숨김 폴더입니다. 에이전트에게 "`.claude/skills`에 무엇이 있는지 보여줘"라고 물어 확인합니다.

[설치 스크립트](https://github.com/simmany/ai-project-template/blob/v1.13.1/.apt/tools/setup/README.md) · [전체 안내](README.md) · [막혔을 때](troubleshooting.md)
