# 문제해결 스킬 (problem-solving)

Claude Code용 스킬. **복잡한 문제를 더 쉬운 문제로 바꾸는** 사고 도구 모음이다.

정해진 질문 대본은 없다. 사고 방식은 자유고 **루프 구조와 검증 게이트만** 지킨다 — 전부 실측 실패에서 나온 가드레일이다.

## 뭘 하나

막혀서 원인을 모를 때 자동으로 발동한다. "막혔다", "근본 원인 찾자", "고쳤는데 또 그러네" 같은 말이 나오면 켜진다.

핵심은 하나다 — **문제해결은 답을 찾는 일이 아니라 남은 경우의 수를 깎는 일이다.** 매 수를 "이게 후보를 몇 개 날리나"로 고른다.

## 담긴 사고 도구 7개

| 파일 | 언제 꺼내나 |
|---|---|
| `reframe` | 문제가 막연하다 / 후보가 수십 개다 |
| `find-the-winner` | 이 결과를 이미 낸 사람이 있을 법하다 |
| `decompose-and-isolate` | 뭔가 안 되는데 원인이 어디인지 모른다 |
| `feedback-loops` | 고쳤는데 되돌아온다 / 출렁인다 |
| `dig-to-bedrock` | "원래 그렇다"가 근거다 / 다 소거했는데 답이 없다 |
| `tree-and-gates` | 재귀가 깊어져 지금 어디인지 흐려졌다 |
| `extract-the-invariant` | 정답 없는 분야의 원리를 세우고 싶다 |

## 설치

### 방법 A — 플러그인으로 (권장, 업데이트가 쉽다)

Claude Code에서:

```
/plugin marketplace add fnfnaldald20-ui/claude-problem-solving
```

그다음 `/plugin install problem-solving`. 나중에 `/plugin marketplace update problem-solving-marketplace`로 최신본을 받는다.

### 방법 B — 폴더째 복사 (간단하다)

```bash
git clone https://github.com/fnfnaldald20-ui/claude-problem-solving.git
cp -r claude-problem-solving/skills/problem-solving ~/.claude/skills/
```

윈도우면 `C:\Users\<이름>\.claude\skills\` 아래에 넣는다. 특정 프로젝트에서만 쓰려면 그 프로젝트의 `.claude/skills/`에 넣는다. 클로드 코드를 새로 켜면 잡힌다.

### 방법 C — claude.ai 웹/앱

`skills/problem-solving` 폴더를 zip으로 묶어 설정 → Capabilities → Skills 에서 업로드한다.

## 구조

```
.claude-plugin/
  plugin.json         플러그인 정의
  marketplace.json    마켓플레이스 정의 (이 저장소 = 마켓플레이스 1개)
skills/
  problem-solving/
    SKILL.md          뼈대 · 공식 · 게이트 3개
    references/       사고 도구 7개 (필요할 때만 열린다)
```

외부 의존이 없다. 절대경로도, 다른 스킬 호출도 없어서 그대로 옮기면 돌아간다.

## 늘리는 법

새 사고법이 검증되면 `skills/problem-solving/references/<이름>.md`로 추가하고 `SKILL.md`의 표에 한 줄 등록한다. 이 스킬은 사고법을 계속 쌓아 가는 **그릇**이다.

등록 전 검사 하나 — **그 사고법이 핵심 공식의 어느 변수를 움직이나?** 대응되는 변수가 없으면 공식이 불완전하거나 그 사고법이 군더더기다.

## 라이선스

MIT
