# elip

ELIP(Explain Like I'm a Partner)는 대화 내용이나 붙여 넣은 자료를 협력사에 보내는 한국어 보고서로 정리하는 Claude 스킬입니다.

대상을 따로 말하지 않으면 같은 프로젝트를 하는 타사 개발 담당자에게 쓰는 글로 봅니다. "팀장님한테", "5살한테"처럼 대상을 말하면 그 대상에 맞춰 설명합니다.

## 기능

- 대상에 맞춘 설명: 나이, 학력, 직무, 관계에 따라 말투와 비유를 바꿉니다.
- 보고서 양식: 요약, 배경, 검증 방법, 결과, 영향, 조치 사항, 미결 사항, 참고 순서로 씁니다.
- 문장 다듬기: AI가 쓴 티가 나는 표현을 고치되 사실과 숫자는 바꾸지 않습니다.
- HTML 보고서: 요청하면 목차와 SVG 그림을 넣은 HTML 파일 하나로 만듭니다.
- 외부 공유 점검: 키, 토큰, 비용, 내부 평가는 보고서에서 빼고 사용자에게 알립니다.

## 파일

| 파일 | 설명 |
|------|------|
| `skills/elip/SKILL.md` | 스킬 본문 |
| `.claude-plugin/plugin.json` | Claude Code 플러그인 정보 |
| `.claude-plugin/marketplace.json` | 이 저장소를 플러그인 마켓플레이스로 쓰기 위한 목록 |
| `elip.skill` | Claude 앱 업로드용 패키지(`elip/SKILL.md`를 묶은 zip) |

## 설치

사용하는 곳에 따라 방법이 다릅니다. Claude 앱에 올린 스킬과 Claude Code에 넣은 스킬은 따로 관리됩니다.

### Claude 앱(claude.ai)

**준비**

| 요금제 | 필요한 설정 |
|--------|-------------|
| Free, Pro, Max | Settings > Capabilities에서 "Code execution and file creation"(새 화면에서는 "Create and edit files")을 켭니다. |
| Team | 기본으로 켜져 있습니다. 조직 소유자가 사용자 스킬을 막았다면 소유자에게 요청합니다. |
| Enterprise | 조직 소유자가 Organization settings > Plugins & skills의 Policy 탭에서 "Code execution and file creation"과 "Skills"를 모두 켜야 합니다. |

**올리기**

1. 이 저장소에서 `elip.skill`을 내려받습니다.
2. 파일 이름을 `elip.zip`으로 바꿉니다. 안내 문서에는 ZIP만 적혀 있어서, `.skill` 그대로 올라가지 않을 때를 대비한 것입니다. 파일 내용은 같습니다.
3. claude.ai에서 Customize > Skills로 갑니다.
4. "+" > "+ Create skill" > "Upload a skill"을 누르고 `elip.zip`을 고릅니다.
5. 목록에 나온 `elip`의 토글이 켜져 있는지 확인합니다.

직접 ZIP을 만들 때는 압축 파일 맨 위에 `elip` 폴더가 있어야 합니다. 즉 `elip/SKILL.md` 구조여야 하고, `SKILL.md`만 바로 압축하면 안 됩니다.

올린 스킬은 내 계정에서만 보입니다. 끄려면 토글을 끄고, 지우려면 토글을 끈 뒤 "..." > Delete를 누릅니다.

### Claude Code: 플러그인으로 설치(권장)

이 저장소는 플러그인이면서 마켓플레이스입니다. 저장소 주소만 있으면 Claude Code 안에서 바로 설치할 수 있습니다.

```
/plugin marketplace add Hoooon22/elip
/plugin install elip@hoooon22
```

- 첫 줄은 이 저장소를 마켓플레이스 `hoooon22`로 등록합니다. `Hoooon22/elip` 대신 `https://github.com/Hoooon22/elip.git`을 써도 됩니다.
- 둘째 줄은 그 마켓플레이스에서 플러그인 `elip`을 설치합니다.
- 설치 후 `/elip:elip`으로 부르거나, "협력사용 보고서로 정리해줘"처럼 요청하면 Claude가 알아서 불러옵니다.
- 새 버전을 받으려면 `/plugin marketplace update hoooon22`를 실행합니다.

팀 전체가 쓰게 하려면 프로젝트의 `.claude/settings.json`에 아래를 넣습니다. 팀원이 그 프로젝트를 열면 설치를 안내받습니다.

```json
{
  "extraKnownMarketplaces": {
    "hoooon22": {
      "source": { "source": "github", "repo": "Hoooon22/elip" }
    }
  },
  "enabledPlugins": {
    "elip@hoooon22": true
  }
}
```

### Claude Code: 스킬 폴더에 직접 복사

플러그인을 쓰지 않을 때는 `skills/elip` 폴더를 아래 중 한 곳에 복사합니다.

| 범위 | 위치 |
|------|------|
| 내 모든 프로젝트 | `~/.claude/skills/elip/SKILL.md` (Windows: `%USERPROFILE%\.claude\skills\elip\SKILL.md`) |
| 특정 프로젝트만 | 그 프로젝트의 `.claude/skills/elip/SKILL.md` |

macOS, Linux:

```bash
git clone https://github.com/Hoooon22/elip.git
mkdir -p ~/.claude/skills
cp -r elip/skills/elip ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/Hoooon22/elip.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse elip\skills\elip "$env:USERPROFILE\.claude\skills\"
```

다시 시작하지 않아도 지금 세션에 바로 반영됩니다. 확인과 사용은 다음과 같이 합니다.

- `/skills`를 입력해 목록에 `elip`이 있는지 봅니다. 보이지 않으면 `/reload-skills`를 실행합니다.
- `/elip`으로 직접 부르거나, "협력사용 보고서로 정리해줘"처럼 요청하면 Claude가 알아서 불러옵니다.

### 그 밖의 방법

- Claude API에서는 Skills API(`/v1/skills`)로 따로 올려야 합니다. claude.ai에 올린 스킬과 공유되지 않습니다. [Agent Skills 문서](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)를 보십시오.
- 메뉴 이름은 앱 업데이트에 따라 바뀔 수 있습니다. 화면이 다르면 [스킬 사용 안내](https://support.claude.com/en/articles/12512180-using-skills-in-claude)를 확인하십시오.

## 사용 예

- "지금까지 내용 협력사용 보고서로 작성해줘"
- "이 장애 내용을 팀장님한테 설명해줘"
- "HTML 보고서로 만들어줘"

## 출처와 라이선스

- [DreambigOu/ELI5](https://github.com/DreambigOu/ELI5)의 `skills/eli5/SKILL.md`를 한국어로 옮기고 고친 것입니다(MIT License).
- 문장 다듬기 규칙은 [blader/humanizer](https://github.com/blader/humanizer)(MIT License)의 패턴 분류를 참고했습니다.

이 저장소도 MIT License를 따릅니다. [LICENSE](LICENSE)를 보십시오.
