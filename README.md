# Prompt habit check

**[한글 설명 보기 ↓](#한글-설명)**

Did you fight with an AI, correct the same thing again and again, or tear up your whole setup? This skill looks back at those moments and shows what you could say differently next time. It also points out when the AI was the one at fault.

**Status: early version. Tried only in Claude chat. Not tried in Orca or other tools, including Claude Code.**

## Install

1. On this page, click **Code > Download ZIP** and unzip it.
2. Open the `skills` folder. The `prompt-habit-check` folder inside is the skill.

**Claude (web or desktop app)**

1. Compress the `prompt-habit-check` folder into its own ZIP.
2. Turn on **Settings > Capabilities > Code execution and file creation** (Free, Pro, Max).
3. Go to **Customize > Skills > + > Create skill > Upload a skill** and pick that ZIP.

**Claude Code (not tried yet)**

Copy the `prompt-habit-check` folder into `~/.claude/skills/`, then type `/prompt-habit-check`.

## Use

Say "check my prompting" (or "말버릇 진단"). The skill first asks which records to look at. It answers in your language, with at most three habits, each with a sentence you can reuse.

Listing your projects and reading other projects depends on the tools available where you run it. If it cannot reach your past chats, paste the conversation that went wrong.

## It adapts to you

Some people shout, some swear, some quietly say "start over". The skill learns your own way of showing frustration before picking moments.

## What it reads and sends

- Reads past chats or session records only when you call it, and only where you choose.
- Never copies or stores your conversations.
- Only if you say yes, it saves a short note (your frustration wording, up to three habits, counts, and your corrections) in your own Claude memory or a local file, so the next check can show what changed. Say "forget it" to remove it.
- Contains instructions only: no scripts, and no outside servers or services.
- The causes it names are the AI's opinion and can be wrong.

## Privacy

See the [Privacy](https://github.com/Mocaenic/prompt-habit-check/blob/main/PRIVACY.md) note.

---

## 한글 설명

AI랑 싸우거나, 같은 걸 몇 번씩 다시 시키거나, 설정을 통째로 갈아엎은 적 있나요? 이 스킬은 그런 순간을 돌아보고, 다음엔 어떻게 말하면 좋을지 알려줘요. AI가 잘못한 것도 따로 짚어줘요.

**초기 버전이에요. Claude 채팅에서만 시험했어요. Orca나 Claude Code 같은 다른 도구에서는 써 보지 않았어요.**

### 설치

1. 이 페이지에서 **Code > Download ZIP**을 눌러 받고 압축을 풀어요.
2. `skills` 폴더 안의 `prompt-habit-check` 폴더가 스킬이에요.

**Claude (웹, 데스크톱 앱)**

1. `prompt-habit-check` 폴더만 따로 ZIP으로 압축해요.
2. **Settings > Capabilities**에서 **Code execution and file creation**을 켜요. (Free, Pro, Max 요금제)
3. **Customize > Skills > + > Create skill > Upload a skill**에서 그 ZIP을 올려요.

**Claude Code (아직 시험 안 함)**

`prompt-habit-check` 폴더를 `~/.claude/skills/`에 복사하고 `/prompt-habit-check`를 입력해요.

### 사용법

"말버릇 진단"이라고 말하면 돼요. 먼저 어느 기록을 볼지 물어보고, 고칠 습관을 많아야 3개까지, 바로 따라 쓸 문장과 함께 알려줘요. 지난 대화를 못 읽는 곳에서는 꼬였던 대화를 붙여넣어 주세요.

사람마다 짜증 내는 말투가 달라요. 소리치는 사람, 욕하는 사람, 조용히 "새로 해"라고 하는 사람. 스킬이 내 말투를 먼저 익히고 장면을 골라요.

### 무엇을 읽고 남기나

- 부를 때만, 고른 곳의 지난 대화만 읽어요.
- 대화를 복사하거나 저장하지 않아요.
- 허락할 때만 짧은 메모(짜증 표현, 습관, 개수, 바로잡은 내용)를 내 Claude 메모리나 컴퓨터에 남겨요. "잊어줘"라고 하면 지워요.
- 지시문만 있어요. 실행 코드도, 외부 서버도 없어요.
- 원인 판단은 AI의 의견이라 틀릴 수 있어요.
