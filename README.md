# DONE — Your Life. Your Game. Your Next Level.

**Stop planning your life. Start playing it.**

DONE turns real life into a 2D side-scrolling adventure. Your goals become missions,
your tasks become quests, and finishing real work earns XP, coins, levels and worlds.

**Play:** https://theananyatyagi.github.io/done-game/

## What's in it

- **A real 2D platformer** — original character, six illustrated worlds, 30 levels
  (4 per world + a boss), one-way platforms, coins, 3 keys per level, checkpoints,
  a gate that stays locked until you find the keys. Keyboard (← → / A D, Space / ↑ / W,
  Esc pause, R restart) and on-screen touch controls.
- **Quest engine** — main, side, daily and weekly quests with difficulty rewards
  (25 / 50 / 100 / 250 XP), subtasks, deadlines, habits, progress. Rewards are paid
  once, only when a quest is really done.
- **Progression** — 100 levels with titles, 30 achievements, unlockable hats,
  5 power-ups, streak and energy, a world map with completion percentages.
- **AI Game Master (Pip)** — Sarvam AI chat that reads your real state and suggests
  the next action, plus a Brain Dump that turns messy notes into editable quests,
  deadlines, subtasks and a suggested schedule. Offline Game Master built in as a
  fallback when no API key is set.
- **Productivity tools** — daily planner + weekly strip, focus timer (25 / 45 / 5),
  quest reminders, analytics, mission history, export / import save.
- **10 Indian languages** — Hindi, Bengali, Marathi, Telugu, Tamil, Gujarati, Kannada,
  Malayalam, Punjabi and Odia. Switch in **Me → Settings → Language**.
- **Pip speaks (Sarvam Bulbul TTS)** — press the speaker on any Game Master reply and
  it is read aloud; the voice follows the language of the text. Turn on
  **Me → Settings → Pip reads replies aloud** to hear every reply.
- **Accounts** — local player profiles with an optional PIN. All data stays in the
  browser (localStorage).

## Using Sarvam AI

Open **Me → Settings**, paste your Sarvam API key, save and press **Test connection**.
The key is stored only in your browser and sent only to `api.sarvam.ai` — `POST /v2/chat/completions`
(model `sarvam-105b`) for the Game Master, and `POST /text-to-speech` (model `bulbul:v3`) for the
voice. Never commit a key to this repo.

## Tech

One self-contained `index.html` (~420 KB): vanilla JS, Canvas 2D, CSS, WebAudio.
No build step, no dependencies, no external assets. The game engine is kept separate
from the quest / AI / progression logic.

## Demo path

Create a player → **Brain Dump** → *Use the example* → **Extract quests** → **Approve**
→ **Home → CONTINUE YOUR ADVENTURE** → tick the 3 subtasks → **Complete mission**
→ **Back to map**.
