# 📚 The Reading Room — Visual Book Maps

A static, no-login visual study library. Books as flowcharts, decision trees, and diagrams.

**Live demo:** `https://YOUR-USERNAME.github.io/reading-room/`

---

## 🗂️ Project Structure

```
/
├── index.html              ← Homepage (search + tile grid)
├── data/
│   └── catalog.json        ← Single source of truth for all tiles
├── books/
│   ├── war-of-art.html
│   ├── obstacle-is-the-way.html
│   └── clean-code.html
└── README.md
```

---

## ➕ Adding a New Book

**Step 1 — Create the HTML file**

Copy any existing book file as a template. Save it as:
```
books/your-book-name.html
```

Make sure to include the nav bar at the top:
```html
<nav class="nav-back">
  <a href="../index.html">← Back to Library</a>
  ...
</nav>
```

**Step 2 — Add one entry to `data/catalog.json`**

```json
{
  "id": "your-book-name",
  "title": "Book Title",
  "author": "Author Name",
  "year": 2024,
  "category": "software",
  "tags": ["tag1", "tag2", "tag3"],
  "description": "One or two sentence summary shown on the tile.",
  "accent": "#c0392b",
  "file": "books/your-book-name.html"
}
```

The `accent` hex colour is the coloured bar at the top of the tile.

**Step 3 — Add a category (only if new)**

In `catalog.json`, under `categories`:
```json
{ "id": "newcategory", "label": "New Category" }
```

**Step 4 — Done. Push to GitHub.**

```bash
git add .
git commit -m "add: Book Title by Author"
git push
```

GitHub Pages auto-deploys. No build step. No CI config needed.

---

## 🚀 Publishing to GitHub Pages

### First time setup

1. Create a new GitHub repository (e.g. `reading-room`)
2. Push this folder to it:
```bash
git init
git add .
git commit -m "initial: reading room"
git remote add origin https://github.com/YOUR-USERNAME/reading-room.git
git push -u origin main
```
3. Go to **Settings → Pages**
4. Under **Source**, select `Deploy from a branch`
5. Choose `main` branch, `/ (root)` folder
6. Click **Save**
7. Your site is live at `https://YOUR-USERNAME.github.io/reading-room/`

### Every update after that
```bash
git add .
git commit -m "add: new book name"
git push
```
GitHub Pages redeploys automatically in ~30 seconds.

---

## 🔍 Search

- Press `/` anywhere on the homepage to focus the search box
- Press `Escape` to clear search
- Search works across: title, author, tags, description

---

## 🎨 Design System

All pages share the same design tokens:
- **Font**: Playfair Display (headings) + DM Mono (body)
- **Paper**: `#f5f0e8` background
- **Ink**: `#0d0d0d` for borders and dark elements
- Each book gets its own **accent colour** (set in catalog.json)

---

## 📄 Legal

All content is original educational commentary — visual interpretations, flowcharts, and diagrams created from scratch. No book text is reproduced. This qualifies as transformational educational fair use. No monetization.

---

*Built with zero dependencies. No framework. No build step. Just HTML, CSS, and vanilla JS.*