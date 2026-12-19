# Divakar Singh — Portfolio Website

The personal portfolio and online resume of Divakar Singh, a backend and real-time systems engineer. The site is plain HTML, CSS and JavaScript, with no framework, no build step and no dependencies to install. GitHub Pages serves the files exactly as they are in the `main` branch.

This guide explains how the site is organised and how to make the most common changes safely.

---

## 1. Files

| File | What it contains |
| --- | --- |
| `index.html` | Home page: hero banner (name, typing text, tags) and the **About** section |
| `skills.html` | **Tech Stack** page: skill categories as tag groups |
| `projects.html` | **Projects & Research** page: one card per project |
| `experience.html` | **Experience & Education** timeline, plus **Research Publications** |
| `resume.html` | One-page resume. The *Download PDF* button prints this page |
| `contact.html` | Email, phone, location and social links (GitHub, LinkedIn, YouTube, Email) |
| `styles.css` | All styling for every page, including print styles for the resume |
| `script.js` | All behaviour: animated background, typing effect, mobile menu, scroll animations, print button |

Every page shares the same `<nav>`, `<footer>`, `styles.css` and `script.js`. There are no shared templates or includes, so **a change to the nav or footer must be made in all six HTML files.**

---

## 2. Running the site locally

You can open any `.html` file directly in a browser. Using a small local server is better, though, because it behaves like GitHub Pages:

```bash
# from the project folder
python -m http.server 8000
```

Then open <http://localhost:8000>. Refresh the browser after each save. If a CSS change doesn't show up, do a hard refresh (`Ctrl + Shift + R`).

In VS Code, the **Live Server** extension does the same job and reloads automatically.

---

## 3. Where the content comes from

The source of truth for career data is **Divakar's CV (PDF)**. When the CV changes, these pages must be updated to match:

| CV section | Update it in |
| --- | --- |
| Name, title, contact line | `resume.html` (header), `index.html` (`<title>` and meta description), `contact.html` |
| Summary | `resume.html` (Summary), `index.html` (About → Background card) |
| Technical Skills | `resume.html` (Technical Skills), `skills.html`, `index.html` (Core Competencies card) |
| Experience | `resume.html` (Experience), `experience.html` (timeline), `projects.html` (project cards) |
| Education | `resume.html` (Education), `experience.html` (timeline) |
| Publications | `resume.html` (Publications), `experience.html` (Publications section), `projects.html` (research cards) |
| Languages | `resume.html` (Languages) |

`resume.html` should match the PDF word for word. The other pages can describe the same work in more detail or in a friendlier tone, but **never add a claim, number or technology that isn't in the CV** without checking with Divakar first.

### Contact details

They appear in more than one place. Keep them identical everywhere:

| Detail | Value | Files |
| --- | --- | --- |
| Email | `hidivakarsingh@gmail.com` | `resume.html`, `contact.html` (three times: details box, *Send Packet* button, email icon) |
| Phone | `+91 97604 17248` | `resume.html`, `contact.html` |
| LinkedIn | `https://www.linkedin.com/in/divakar-singh-232a9b22b` | `resume.html`, `contact.html` |
| GitHub | `https://github.com/Singh-Divakar` | `contact.html` |
| YouTube | `https://www.youtube.com/@BytewiseAcademyComputer` | `resume.html`, `contact.html` |

To find every place a value appears, search the whole project (VS Code: `Ctrl + Shift + F`).

---

## 4. Common tasks

### 4.1 Add a project card (`projects.html`)

Copy an existing card inside `<div class="grid grid-2">`, paste it where you want it, then change the icon, number, title, description and tags:

```html
<div class="project-card glass-card">
    <div class="project-image">
        <span class="project-icon">🚄</span>
        <div class="project-number">#13</div>
    </div>
    <div class="project-content">
        <h3 class="project-title">Project Name</h3>
        <p class="project-description">
            One or two sentences: what was built, with what, and for whom.
        </p>
        <div class="project-tech">
            <code class="tech-tag">C++</code>
            <code class="tech-tag">Qt</code>
        </div>
    </div>
</div>
```

- If you insert a card in the middle, renumber the cards after it (`#01`, `#02`, …).
- The grid has two columns, so an even number of cards looks tidiest.

### 4.2 Add a skill (`skills.html`)

Add one line inside the right category's `<div class="skill-tags">`:

```html
<code class="skill-tag">WebSocket</code>
```

To add a whole category, copy an existing `<div class="skill-category">` block and change the emoji and heading.

### 4.3 Add a job or degree (`experience.html`)

Copy a `<div class="timeline-item">` block. The newest item goes at the top.

```html
<div class="timeline-item">
    <div class="timeline-dot"></div>
    <div class="timeline-content glass-card">
        <div class="timeline-date">Jan 2027 – Present</div>
        <h3 class="timeline-title">Job Title</h3>
        <div class="timeline-company">Company · City, Country</div>
        <p class="timeline-description">
            What you did there.
        </p>
    </div>
</div>
```

You can put several `<p class="timeline-description">` paragraphs in one item; the CSS spaces them out.

Remember to add the same job to `resume.html` too (see 4.5).

### 4.4 Add a publication

Add it in **two places**:

1. `experience.html`: copy an `<article class="publication-item glass-card">` block. Set the venue badge (for example `IEEE`, `Springer`, `Submitted`), year, title, authors and source. Wrap Divakar's name in `<strong>`.
2. `resume.html`: add an `<li>` to `<ul class="resume-pubs">` in the same citation format as the others.

### 4.5 Update the resume (`resume.html`)

The resume is built from a few simple classes:

| Class | Use |
| --- | --- |
| `resume-section` | One section (Summary, Experience, …) with an `<h2>` heading |
| `resume-entry` | One job or degree |
| `resume-entry-row` | A line with text on the left and the date or location on the right |
| `resume-date` | Date on the right side of a row |
| `resume-org` | Company or university name (italic) |
| `resume-subhead` | Small heading that groups bullets inside a job, such as "Metro Rail Signalling (DMRC)" |

**Download PDF button:** this calls the browser's print dialog (`window.print()` in `script.js`). The `@media print` rules in `styles.css` turn the page into a clean black-on-white document (paper size comes from the browser's print settings) and hide the nav, footer and buttons. After editing the resume, **always check print preview** (`Ctrl + P`) and make sure it still looks right and fits the expected number of pages.

Anything with the class `no-print` is hidden when printing.

### 4.6 Change the typing text on the home page

Edit the `phrases` array in `initTypingEffect()` in `script.js`:

```js
const phrases = [
  'Backend & Real-Time Systems Engineer',
  'C++ / Qt / C# Developer',
  // ...
];
```

Keep each phrase short (about 40 characters or fewer) so it fits on one line on mobile.

### 4.7 Add a page to the navigation

1. Create the new page by copying an existing one (for example `contact.html`), so it keeps the same `<head>`, nav, footer and script.
2. Add a `<li>` with the new link to the `<ul class="nav-menu">` in **all** HTML files.
3. On the new page, give its own nav link the `active` class.

### 4.8 Update the footer year

The footer text (`© 2026 Divakar Singh`) is repeated in all six HTML files. Use project-wide find and replace.

---

## 5. Styling rules

`styles.css` starts with a set of **design tokens** (CSS variables) in `:root`. Use them instead of hard-coding values, so the whole site stays consistent:

```css
color: var(--color-text-secondary);     /* not #9a95b0 */
padding: var(--space-4);                /* not 16px */
font-family: var(--font-mono);
border-radius: var(--radius-md);
```

The most useful tokens:

- **Colours:** `--color-accent-primary` (purple), `--color-accent-secondary` (cyan), `--color-text-primary`, `--color-text-secondary`, `--color-text-muted`
- **Spacing:** `--space-1` to `--space-24`
- **Font sizes:** `--font-size-xs` to `--font-size-5xl`
- **Fonts:** `--font-primary` (Inter) for text, `--font-mono` (JetBrains Mono) for code-style labels

The file is divided into labelled sections (Navigation, Hero, Projects, Experience Timeline, Resume Page, Responsive, and so on). Put new rules in the matching section. Responsive overrides go in the **Responsive** sections near the end of the file:

- Tablet: up to 1024px wide
- Mobile: up to 768px wide
- Small mobile: up to 480px wide

Escape special characters in HTML text: write `&amp;` for `&`, `&lt;` for `<` and `&gt;` for `>`.

---

## 6. How `script.js` works

Everything starts in the `DOMContentLoaded` handler near the bottom of the file, which calls each feature's `init…` function. Each function checks whether its elements exist on the current page, so it is safe to load the same script on every page.

| Function | What it does |
| --- | --- |
| `initMatrixRain()` | Animated particle background on the `<canvas id="matrix-bg">` |
| `initTypingEffect()` | Typing text under the name on the home page |
| `initMobileMenu()` | Hamburger menu on small screens |
| `initNavigation()` / `setActiveNavLink()` | Links between pages and highlighting of the current page |
| `updateActiveNavOnScroll()` | Switches between *Home* and *About* in the nav while scrolling `index.html` |
| Scroll animation observer | Fades cards in as they scroll into view |
| `resumePrint` click handler | Opens the print dialog for the resume |

You rarely need to touch this file except to change the typing phrases.

---

## 7. Checklist before pushing

1. Open every page you changed in the browser and check that nothing looks broken.
2. Shrink the browser window (or use DevTools device mode, `F12` → `Ctrl + Shift + M`) to check mobile layout.
3. If you changed `resume.html`, check print preview.
4. Open DevTools → **Console** and make sure there are no red errors.
5. Check that every link you added works.
6. If you changed career data, compare it with the CV once more.

---

## 8. Publishing

The site is published by **GitHub Pages** from the `main` branch of `Singh-Divakar/divakar123.github.io`. Pushing to `main` publishes the change, usually within a minute or two.

```bash
git checkout -b update-projects          # work on a branch
# ...edit files...
git add projects.html
git commit -m "Add fleet management project"
git push -u origin update-projects
```

Then open a pull request on GitHub so Divakar can review it before it's merged into `main`. **Don't push straight to `main`:** whatever is on `main` is live.

If a change doesn't appear on the live site after a few minutes, check the **Actions** tab on GitHub for a failed Pages deployment, then do a hard refresh in the browser.
