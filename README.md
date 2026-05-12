# Omer Kemeny — Portfolio Website

A static personal portfolio site built with plain HTML, CSS, and a small JavaScript file for mobile navigation.

## Files

| File         | Purpose                                      |
|--------------|----------------------------------------------|
| `index.html` | All page content and structure               |
| `styles.css` | All styles, including CSS variables          |
| `script.js`  | Mobile hamburger menu toggle (22 lines)      |

---

## Running Locally

No build step required. Open `index.html` directly in any browser, or serve it with a local server to avoid any potential fetch quirks:

```bash
# Python 3
python -m http.server 8000

# Node.js (no install needed)
npx serve .
```

Then visit `http://localhost:8000`.

---

## Deploying to GitHub Pages

### Option A — Personal site (yourusername.github.io)

1. Create a GitHub repository named exactly `omerkemeny.github.io`.
2. Push all files to the `main` branch:
   ```bash
   git init
   git add index.html styles.css script.js
   git commit -m "Initial portfolio"
   git remote add origin https://github.com/omerkemeny/omerkemeny.github.io.git
   git push -u origin main
   ```
3. GitHub Pages will automatically serve the site at `https://omerkemeny.github.io`.

### Option B — Project repo (any repo name)

1. Push the files to any public GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Source**, select `Deploy from a branch`, choose `main`, and root (`/`).
4. The site will be available at `https://omerkemeny.github.io/<repo-name>/`.

---

## Customisation

### Colors
All colors are CSS variables at the top of `styles.css` inside `:root { ... }`. Change `--color-accent` to retheme the entire site.

### Adding a project
Copy an existing `<article class="project-card">` block inside the correct `<div class="project-group">` in `index.html`. Update the title, description, tech tags, and GitHub link.

### Publishing a placeholder link
Find the `<span class="btn btn--sm btn--outline btn--disabled">` for the project and replace it with:
```html
<a href="https://github.com/omerkemeny/YOUR_REPO"
   target="_blank" rel="noopener noreferrer"
   class="btn btn--sm btn--outline">GitHub</a>
```

### Links reference
| Location       | Variable / element                    |
|----------------|---------------------------------------|
| GitHub profile | `href="https://github.com/omerkemeny?tab=repositories"` (appears in nav hero + footer) |
| LinkedIn       | `href="https://linkedin.com/in/omer-kemeny-759233259"` |
| Email          | `href="mailto:omerkemeny@gmail.com"`  |
