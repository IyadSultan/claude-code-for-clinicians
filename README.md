# Claude Code for Clinicians — web edition

This is the Jekyll source for the free web edition of *Claude Code for
Doctors, Nurses, Pharmacists and Everyone Else*. The paperback/Kindle source
lives separately in the manuscript folder; this site is generated from it
(see `build_jekyll_site.py` in that folder — rerun it after editing a
chapter there, then copy the updated files here, or point it at this repo
directly and rerun).

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

Visit `http://localhost:4000/claude-code-for-clinicians/` (or whatever
`baseurl` is set to in `_config.yml`).

## Deploying to GitHub Pages

1. Create a new GitHub repo (`IyadSultan/claude-code-for-clinicians`, to sit
   alongside the existing `IyadSultan/CCI.io` repo).
2. Push this folder's contents to that repo's `main` branch.
3. In the repo's Settings → Pages, set the source to "Deploy from a branch"
   → `main` → `/ (root)`. GitHub Pages will build it automatically (it
   already includes the `github-pages` gem in the Gemfile, which is what
   GitHub's own build environment uses).
4. Update `_config.yml`'s `url` and `baseurl` to match the real repo name
   before the first deploy, or requests for CSS/images will 404.
5. Optional: to serve from a bare custom domain instead of
   `<user>.github.io/<repo>/`, add a `CNAME` file with the domain name and
   set `baseurl: ""`.
6. Optional: link this site from the CCI.io course site (`prompt_engineering/`
   repo) so students can jump from the course into the book.

## Structure

- `front/` — Foreword, Introduction
- `part0/` … `part5/` — chapters, one file each, mirroring the book's parts
- `appendices/` — Cheat Sheet, Agent SDK
- `assets/screenshots/` — the book's 22 figures
- `assets/cover/` — cover art (`front-cover.jpg` is the current pick;
  `concepts/` holds the alternates, git-ignored)
- `index.md` — landing page / hero
- `toc.md` — full table of contents
- `license.md` (front-mattered `LICENSE.md`) — reading/reuse terms

## Updating after a manuscript edit

The conversion script that generated these pages lives with the manuscript.
Rerunning it will regenerate every chapter page from the source `.md` files,
overwriting hand-edits made directly here — so make manuscript edits in the
source folder, then rerun the conversion, rather than editing the generated
pages in this repo directly. `index.md`, `toc.md`'s styling, `license.md`,
and the layout/CSS are hand-authored and won't be touched by a rerun (though
`toc.md`'s *content* is regenerated each time, since the chapter list can
change).
