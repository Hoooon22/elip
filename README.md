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
| `elip/SKILL.md` | 스킬 본문 |
| `elip.skill` | 설치용 패키지(`elip/SKILL.md`를 묶은 zip) |

## 설치

- Claude 앱: 설정의 Skills 메뉴에서 `elip.skill`을 올립니다.
- Claude Code: `elip` 폴더를 `~/.claude/skills/` 아래에 복사합니다.

## 사용 예

- "지금까지 내용 협력사용 보고서로 작성해줘"
- "이 장애 내용을 팀장님한테 설명해줘"
- "HTML 보고서로 만들어줘"

## 출처와 라이선스

- [DreambigOu/ELI5](https://github.com/DreambigOu/ELI5)의 `skills/eli5/SKILL.md`를 한국어로 옮기고 고친 것입니다(MIT License).
- 문장 다듬기 규칙은 [blader/humanizer](https://github.com/blader/humanizer)(MIT License)의 패턴 분류를 참고했습니다.

이 저장소도 MIT License를 따릅니다. [LICENSE](LICENSE)를 보십시오.
