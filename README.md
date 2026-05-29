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

## Setup (GitHub Pages)

### 1. Create a repository

Go to [github.com/new](https://github.com/new) and create a new **public** repository (e.g. `jpnotebook`).

### 2. Push the file

```bash
git init
git add index.html README.md
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/jpnotebook.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. Open the repository on GitHub
2. Go to **Settings** → **Pages** (left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Set branch to `main` and folder to `/ (root)`
5. Click **Save**

Your page will be live at:

```
https://YOUR_USERNAME.github.io/jpnotebook/
```

It may take 1–2 minutes for the first deploy.

## Usage tips

- **Paste text** — paste anything; formatting is stripped automatically (plain text only)
- **Yomitan** — hover over any kanji/word while the Yomitan extension is active
- **Vertical mode** — best combined with Mincho font for authentic book/manga feel
- **Navigate days** — click the date label for a dropdown of all saved days with character counts
- All settings (font size, font type, vertical mode) persist in `localStorage`
