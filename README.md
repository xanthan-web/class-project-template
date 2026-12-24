# Class Project Template

A collaborative, multi-author website template for course-based digital projects — built on the [Xanthan](https://github.com/xanthan-web/xanthan-web.github.io) framework, hosted on GitHub Pages.

**[Live demo](https://xanthan-web.github.io/class-project-template)** · **[Xanthan docs](https://xanthan-web.github.io/docs/)**

---

## What This Is

This template is designed for instructors running collaborative digital humanities, public history, or research projects where students each contribute an essay or artifact to a shared, public-facing site.

The model: one repository, one instructor-managed homepage, many student-authored essay subfolders. The homepage auto-generates a card grid from whatever essay pages exist — no manual linking required as students add their work throughout the semester.

A finished example: [UNM Campus History](https://amaranth.unm.edu/campus-history/)

---

## Structure

```
essays/
  student-project-name/
    index.md        ← student's essay (any layout)
    images/         ← essay-specific images
index.md            ← auto-generated card grid from essays/
about.md            ← course/project description
instructions.md     ← this class's own page: the assignment, the folder to copy, the due date
docs/               ← full Xanthan documentation (synced from framework)
```

The homepage card grid is driven by a Liquid query over all pages under `essays/` — no config changes needed as projects are added:

```liquid
{% assign cards = site.pages | where_exp: "p", "p.path contains 'essays/'" %}
{% include cards/card-grid.html cards=cards %}
```

Card content (title, thumbnail, summary) comes from each essay's front matter.

---

## Included Sample Essays

Three AI-generated placeholder essays on Southwest food history demonstrate the full range of Xanthan components:

- Standard essay layout with images and pullquotes
- ScrollStory layout with fixed background images and scroll-driven text boxes
- Figures, carousels, and caption formatting

These are meant to be replaced by real student work. They're useful as structural references while you're setting up.

---

## Instructions for You and for Students

The steps every class shares are in the bundled documentation, written once:

- **Run a Class Project** (`docs/teaching/`) is for you: what to decide before the first class, how each student gets their own copy of the site (a fork), and how to review their work before it is published (a pull request).
- **Add Your Work to a Class Site** (`docs/teaching/students`) is for students who have never used GitHub: get your own copy, make your page, hand it in.

`instructions.md` is the page for your own class. Each section holds a prompt for you to replace: the assignment, the address of the repository, the folder to copy, the due date. All three pages are in the site's menu under **Instructions**. Once the semester is over, take that menu item out.

---

## Getting Started

1. Click **"Use this template"** on GitHub to create your own repository
2. Enable GitHub Pages in your repo settings (source: **Deploy from a branch**, then `main`)
3. Edit `index.md` and `about.md` for your course
4. Update `_data/nav-top.yml` if you want to adjust navigation
5. Update `_config.yml` (at minimum, set `title` and `baseurl`)
6. Read `docs/teaching/` before the first class, fill in `instructions.md`, and send students to it

---

## Relationship to Xanthan

This template is one of five maintained distributions of the Xanthan framework. On the Xanthan site it is called Essay Collection:

| Template | Purpose |
|---|---|
| [Portfolio](https://github.com/xanthan-web/portfolio-template) | Single-author personal or academic site |
| **Essay Collection** | Multi-author collaborative course site |
| [Object Collection](https://github.com/xanthan-web/object-collection-template) | A collection built around things, with a grid, a gallery and a map |
| [Museum Exhibit](https://github.com/xanthan-web/museum-exhibit-template) | Objects curated into themed rooms, with essays and guided routes |
| [ScrollStory](https://github.com/xanthan-web/scrollstory-template) | Single immersive scrolling narrative |

Framework updates (components, layouts, CSS, docs) are synced from the main [Xanthan](https://github.com/xanthan-web/xanthan-web.github.io) repository via GitHub Actions. `XANTHAN_CHANGELOG.md` tracks what changed with each sync. Template-specific files (`_config.yml`, nav data, content pages) are not overwritten by syncs.

All Xanthan components are available in this template — the full component library is documented in `docs/reference/component-library`.

---

## Local Preview

```bash
docker compose up
```

Then open `http://localhost:4000`. `docs/reference/working-locally.md` has the details.

