# jpnotebook

A minimal browser-based notepad for reading and studying Japanese, with [Yomitan](https://github.com/yomidevs/yomitan) support and per-day note saving.

## Features

- **Per-day notes** — each day's text is saved separately; navigate with the `‹` / `›` arrows or click the date to pick any saved day
- **Auto-save** — content saves to `localStorage` automatically as you type
- **Vertical text (縦)** — toggle `writing-mode: vertical-rl` for manga/novel-style reading
- **Mincho / Gothic (明)** — switch between serif (Mincho) and sans-serif (Gothic) fonts
- **Font size** — A− / A+ buttons, 10–48 px range, persisted across sessions
- **Character count** — live non-whitespace character count
- **Yomitan compatible** — text lives in a `contenteditable` div, so Yomitan can scan every word

