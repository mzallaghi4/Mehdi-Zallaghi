# Mehdi — academic website

A multi-page Jekyll site for GitHub Pages (Markdown, Liquid, plain CSS; no extra plugins). Optional fields that are left blank are not rendered.

## 1. Edit the basics

- Site title, tagline, description, email, and profile links: `_config.yml` (`title`, `tagline`, `description`, `contact.email`, `profiles`).
- Navigation labels and order: `_data/navigation.yml`.
- Biography: `about.md`. Research text: `research.md`. CV summary: `cv.md`. Home text: `index.md`.
- Contact: set `contact.email` and add URLs under `profiles` in `_config.yml`. Blank entries are hidden.

## 2. Add content

**Publication.** Open `_data/publications.yml`, replace `[]` with entries:

```yaml
- title: "Title"
  authors: "A. Author, B. Author"
  year: 2026
  venue: "Journal or conference"
  status: peer-reviewed     # peer-reviewed | preprint | accepted | in-preparation
  doi: "10.xxxx/xxxxx"      # optional, DOI only
  paper: "https://..."      # optional; URL or /assets/papers/file.pdf
  code: "https://github.com/..."   # optional
  bibtex: "/assets/bibtex/key.bib" # optional
```

Entries are sorted newest first by `year`.

**Teaching.** Same pattern in `_data/teaching.yml` (`course`, `institution`, `role`, `term`, optional `materials`).

**Technical note.** Copy `_notes/example-note.md` to a new file such as `_notes/my-note.md`, change the front matter, and remove `published: false`. Write math with double dollar signs: `$$ ... $$` inside a sentence for inline math, or on separate lines for display math (kramdown converts these for MathJax). MathJax loads only on note pages (or any page with `math: true` in its front matter).

**Profile photo.** Put the image at `assets/img/profile.jpg` (or change `profile.photo`) and set `profile.photo_enabled: true`.

**PDF CV.** Put the file at `assets/cv/cv.pdf` and set `cv.pdf_enabled: true`.

## 3. Preview locally

```bash
bundle install
bundle exec jekyll serve
```

Open http://127.0.0.1:4000 (include your `baseurl` if you set one).

## 4. Set `url` and `baseurl`

- User site (repository named `USERNAME.github.io`): `url: "https://USERNAME.github.io"`, `baseurl: ""`.
- Project site (repository `REPOSITORY`): `url: "https://USERNAME.github.io"`, `baseurl: "/REPOSITORY"`.

All internal links use `relative_url`, so they follow `baseurl`.

## 5. Publish

1. Push the repository contents (root of the `main` branch) to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. Wait for the build to finish and open the published URL.

## 6. Check the deployed site

- Every menu item opens a page and the current page is highlighted.
- Styles load on all pages, including `/404.html` for a wrong address.
- On a published note, equations render (not raw `$$`) and wide equations scroll on a phone-width window.
- Optional links (email, profiles, CV PDF, photo, publication DOI/code/BibTeX) appear only when filled in and open correctly.
