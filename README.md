# Google Earth Engine (GEOG 567)

A working-draft textbook for **GEOG 567, Geospatial Data Analysis with Google Earth Engine**, at UNC-Chapel Hill, written by David
Parr from the course lectures. It is a [Quarto](https://quarto.org) book, set up the same way as the
[GEOG 215](https://github.com/dparr1/geog-215-spatial-data-science),
[GEOG 370](https://github.com/dparr1/geog-370-geographic-information-science) and
[GEOG 491](https://github.com/dparr1/geog-491-principles-of-gis) textbooks: the same
sign-in, progress tracking, quizzes, questions, polls, glossary, references, admin page and
home-screen app. It was copied from the GEOG 491 repo, which has no R, so this book has no R either.

The book is published in two places from this repo:

| Site | Who can read it | Built by |
|---|---|---|
| **https://geog567.org** | Students on the class roster, after signing in with an emailed code. Their progress is recorded for the instructor. | Cloudflare Workers Builds (`wrangler.jsonc`, `scripts/cloudflare-build.sh`) |
| **https://daveparr.com/google-earth-engine/** | Anyone. No sign-in, and nothing is recorded. | GitHub Action (`.github/workflows/publish.yml`), which commits the rendered book into the `daveparr.com` repo once the `DAVEPARR_DEPLOY_KEY` secret is set |

Both rebuild automatically on every push to `main`. **Neither is live yet**: see
[Setting up geog567.org](#setting-up-geog567org) below.

## Setting up geog567.org

Everything in the repo is ready; these are the one-time steps outside it.

### 1. Cloudflare (hosting)

1. **Add the domain.** If geog567.org isn't already on Cloudflare, add it (Websites ▸ Add a domain)
   and point the registrar's nameservers at Cloudflare.
2. **Create the Worker from this repo.** Workers & Pages ▸ Create ▸ Import a repository ▸
   `dparr1/geog-567-google-earth-engine`. Keep the Worker name `geog-567-google-earth-engine` (it must
   match `name` in `wrangler.jsonc`), production branch `main`, and the deploy command
   `npx wrangler deploy`. Leave the build command empty: `wrangler deploy` runs
   `scripts/cloudflare-build.sh` itself (it installs Quarto, renders the gated book with the
   `geog567` profile, and copies in the admin page and app files).
3. **Attach the domain.** Worker ▸ Settings ▸ Domains & Routes ▸ Add ▸ Custom domain ▸
   `geog567.org` (and `www.geog567.org` if you want it).

Cloudflare then builds a preview for every branch, and merging into `main` publishes geog567.org.

### 2. Supabase (sign-in and progress)

geog567.org shares the **existing** Supabase project with geog215.org and geog370.org, filed under
course code `geog567`. No new project is needed. In that project:

1. **SQL Editor:** add the course and the address that question emails go to:
   ```sql
   insert into public.courses (course, title, site_url)
   values ('geog567', 'GEOG 567: Geospatial Data Analysis with Google Earth Engine', 'https://geog567.org')
   on conflict (course) do nothing;
   update public.courses set questions_email = 'daveparr@unc.edu' where course = 'geog567';
   ```
2. **Authentication ▸ URL Configuration ▸ Redirect URLs:** add `https://geog567.org/**`. Without it,
   the emailed sign-in link won't bring students back to geog567.org (the 6-digit code still works).
3. **Email templates:** if they still say "GEOG 215," reword them as described for GEOG 370, since
   one template serves every course.
4. **Students:** at https://geog567.org/admin/ (or either other admin page), pick **GEOG 567** in the
   Course picker, then **Add students**. An instructor with an empty `courses` list already sees
   GEOG 567; a GEOG 567-only TA is
   `insert into public.instructors (email, courses) values ('ta@unc.edu', '{geog567}');`

Details, and how to test the sign-in, are in `supabase/README.md`.

### 3. Resend (email)

Nothing to do. Sign-in and question emails go out from `mail.geog215.org`, the same as for GEOG 370
(Supabase has one SMTP sender per project).

### 4. GitHub (public copy and PDF)

- **daveparr.com copy:** add a deploy key with write access to the `daveparr.com` repo (its Settings ▸
  Deploy keys) and save the private half as this repo's `DAVEPARR_DEPLOY_KEY` Actions secret. Until
  then the Action still renders the book and PDF but skips publishing to daveparr.com.
- **PDF:** the Action publishes the PDF to this repo's `textbook-pdf` release on every push to
  `main`, and the books' "Download PDF" links point there:
  https://github.com/dparr1/geog-567-google-earth-engine/releases/download/textbook-pdf/Google-Earth-Engine.pdf

### 5. Google Tag Manager and Google Analytics

geog567.org loads the Google Tag Manager container `GTM-K9P9ZMLC` and the GA4 Google tag
`G-GREV8EM7D7` on every page (`assets/google-tag.html` in the head and
`assets/google-tag-body.html` just inside the body, both added by `_quarto-geog567.yml`). GA4 page
views come from the Google tag in that file, so don't also add a GA4 tag for `G-GREV8EM7D7` inside
the Tag Manager container, or page views count twice. The daveparr.com copy and the PDF don't get
either. The privacy policy lists Google Tag Manager and Google Analytics.

## Site layout

Every page has a top menu: **Welcome**, **Syllabus**, **Course resources**, **About**, and
**Textbook**. In the sidebar these are two parts, *Course* and *Textbook*.

| Page | File | Sign-in on geog567.org |
|---|---|---|
| Welcome (home page) | `index.qmd` | Public |
| Syllabus | `syllabus.qmd` | Public |
| Course resources: staff and office hours, class meetings, modules, schedule, deadlines | `materials.qmd` | Students only |
| About | `about.qmd` | Public |
| Privacy policy (linked from the sign-in screen and page footer) | `privacy.qmd` | Public |
| Student services (linked from the syllabus) | `student-services.qmd` | Public |
| Textbook: preface, units, chapters, chapter quizzes, glossary, references | `preface.qmd`, `units/`, `chapters/`, `glossary.qmd`, `references.qmd` | Students only |

The Welcome, Syllabus and Course resources pages come from the GEOG 567 syllabus Google Doc
(Spring 2026 revision). Update the office hours, class schedule and deadlines on `materials.qmd`, and
the meeting times on `index.qmd` and `syllabus.qmd`, for each new term.

The public pages are listed in `PUBLIC_PAGES` in `assets/auth-gate.html`; keep that list in step with
the menu in `_quarto-site.yml`.

daveparr.com/google-earth-engine/ and the PDF textbook get **only the textbook**: the unit pages,
chapters, glossary and references, with the Preface as the first page, no top menu, and **no
quizzes** (those are only on geog567.org). Links to quiz pages on the unit pages and in the Preface
are wrapped in `::: {.content-hidden when-profile="textbook"}`. The `textbook` profile
(`_quarto-textbook.yml`) lists those chapters, and `_quarto-site.yml` lists the full site; one of the
two is always active, and `site` is the default. A new chapter goes in both files.

## What's in the book

The units and chapters follow the five units of the GEOG 567 syllabus. Every chapter is a **stub**
for now (a title, a "being written" note, and empty Learning objectives and Summary sections), and no
chapter has a quiz yet.

| Unit | Chapter |
|:--|:--|
| 1. Earth Engine Basics (`units/unit-1.qmd`) | 1. Getting Started with Earth Engine (`chapters/earth-engine-basics.qmd`) |
| 2. Image Processing (`units/unit-2.qmd`) | 2. Image Processing in Earth Engine (`chapters/image-processing.qmd`) |
| 3. Supervised Classification (`units/unit-3.qmd`) | 3. Supervised Classification (`chapters/supervised-classification.qmd`) |
| 4. Change Detection (`units/unit-4.qmd`) | 4. Change Detection (`chapters/change-detection.qmd`) |
| 5. Earth Engine Applications (`units/unit-5.qmd`) | 5. Earth Engine Applications (`chapters/earth-engine-applications.qmd`) |

`glossary.yml` starts with a handful of Earth Engine terms, and `references.bib` with the course's
Springer text (Cardille et al., 2023) and the Earth Engine paper (Gorelick et al., 2017).

To add more:

1. **A unit:** copy `_templates/unit.qmd` to `units/unit-<n>.qmd` and add it as a `part` in both
   `_quarto-site.yml` and `_quarto-textbook.yml`.
2. **A chapter:** copy `_templates/chapter.qmd` to `chapters/<chapter>.qmd` and list it under its unit
   in both files. Describe the unit in the Preface's *How this book is organized*, and link the chapter
   from the *Modules and the textbook* table on `materials.qmd`.
3. **Its quiz:** copy `_templates/chapter-quiz.qmd` to `chapters/<chapter>-quiz.qmd` (listed right
   after the chapter, in `_quarto-site.yml` only) and write `quizzes/<chapter>.json` from
   `_templates/quiz-bank.json`. Add the bank's `id` to `BOOK_ORDER` in `admin/index.html`. See
   `quizzes/README.md`.
4. **A unit quiz:** `_templates/unit-quiz.qmd` and a `quizzes/unit-<n>.json` that lists the unit's
   chapter banks.
5. **Key terms:** add them to `glossary.yml`. They get hover definitions in the chapters and appear on
   the Glossary page.
6. **References:** add BibTeX entries to `references.bib` and cite them as `[@key]`. Every cited work
   appears once, on the References page at the end of the book (`chapters/_metadata.yml` turns off the
   per-chapter lists).

Readers get:

- **Hover definitions for key terms** from `glossary.yml` (`filters/glossary/`).
- **Duolingo-style chapter quizzes** (`assets/quiz/`): multiple choice, true/false, fill in the
  blank, and put-the-tiles-in-order questions, with the instructor cartoon, sounds, scores and the
  weekly leaderboard.
- **Self-check questions** inside chapters, written as plain HTML that uses the
  [webexercises](https://psyteachr.github.io/webexercises/) CSS and JS in `include/` (no R needed).
- **Ask a question** on highlighted text, **polls and surveys**, **announcements** (push
  notifications), and a reading settings menu ("Aa").

## How the site works

- **Rendering.** `_quarto.yml` defines the book. There is no executable code, so Quarto alone renders
  it, locally, in the GitHub Action, and on Cloudflare.
- **geog567.org profile.** `quarto render --profile geog567` (`_quarto-geog567.yml`) adds the sign-in
  gate (`assets/auth-gate.html`), the app files, questions, polls and notifications.
- **Sign-in and progress.** The same [Supabase](https://supabase.com) project as geog215.org holds
  the roster and progress; every row is filed under course `geog567`. Students type their email and
  receive a one-time code or link, sent through Resend from `mail.geog215.org`. Only GEOG 567 roster
  and instructor emails can sign in.
- **Admin page.** https://geog567.org/admin/ (`admin/index.html`) is the same admin page as
  geog215.org/admin/; pick GEOG 567 in its Course picker. It is copied only into the geog567.org
  build, never the public copy.
- **Home-screen app.** geog567.org can be added to a phone's home screen, where it opens full screen
  with its own icon (the cover's wizard dragon with a Navy "567" band). `pwa/` holds the manifest, icons,
  iPhone/iPad loading screens (made from `images/cover.jpg`), an offline page, and a service worker
  that saves pages a student has opened so they load offline. Supabase requests and `/admin/` are
  never cached. `assets/pwa-head.html` links them in (geog567 profile only), and the Cloudflare build
  copies them to the site root. After changing the cover, rerun `python3 scripts/make-splash.py` and
  `python3 scripts/make-icons.py path/to/AtkinsonHyperlegibleNext-ExtraBold.ttf`.
- **Colors.** Only colors from UNC's brand palette (https://identity.unc.edu/brand/color/): a Clay
  top menu with black text and a Navy line under it, Navy headings and buttons, and Carolina Blue
  accents (`assets/unc-colors.scss`). The sign-in screen, questions, polls, notifications, quizzes,
  self-check questions, reading settings and grade table use the same palette. The admin page and
  the quiz's instructor cartoon keep their own colors.

## Repository layout

| Path | Contents |
|---|---|
| `index.qmd`, `syllabus.qmd`, `materials.qmd`, `about.qmd`, `privacy.qmd`, `student-services.qmd` | Course pages |
| `preface.qmd` | Textbook preface |
| `units/`, `chapters/` | Unit pages, and one `.qmd` per chapter plus its `-quiz.qmd` page |
| `_templates/` | Templates for a unit, chapter, chapter quiz, unit quiz and quiz bank (never rendered) |
| `quizzes/` | Chapter quiz question banks (JSON) and how to write them |
| `assets/quiz/` | The quiz engine (`quiz.js`, `quiz.css`), including the instructor cartoon |
| `assets/auth-gate.html` | The geog567.org sign-in screen and progress tracking |
| `admin/` | The instructor admin page |
| `supabase/` | How geog567.org uses the shared Supabase database |
| `images/` | The cover and figures |
| `glossary.yml`, `glossary.qmd` | Key terms and definitions, and the Glossary page built from them |
| `references.bib`, `references.qmd` | Cited works, and the References page built from them |
| `filters/glossary/` | Lua filter, script, and styles for the hover definitions |
| `include/` | webexercises CSS and JS |
| `_extensions/` | Quarto extension for the PDF (PrettyPDF), with this book's heading styles |
| `assets/pdf-*.tex`, `filters/pdf-characters.lua` | PDF cover, front pages, and font fallbacks |
| `scripts/cloudflare-build.sh` | Cloudflare build: installs Quarto and renders the gated book |
| `scripts/figures/` | Python scripts that draw the chapters' figures |
| `pwa/`, `assets/pwa-head.html`, `scripts/make-icons.py`, `scripts/make-splash.py` | The home-screen app: manifest, icons, loading screens, offline page and service worker |

## Working on the book

```sh
quarto preview                      # full site without the sign-in gate, live reload
quarto render --profile geog567     # geog567.org version, with the sign-in gate
quarto preview --profile textbook   # daveparr.com version: textbook only, no quizzes (the
                                    # Action also copies preface.qmd over index.qmd first)
quarto render --to PrettyPDF-pdf --profile textbook   # the PDF textbook, no quizzes
```

The PDF needs a LaTeX install (TinyTeX: `quarto install tinytex`). Its cover is `images/cover.jpg`,
placed full-page by `assets/pdf-cover.tex`. The copyright, dedication, and table of contents pages
are in `assets/pdf-front-pages.tex`.

Changes go through a pull request into `main`; Cloudflare builds a preview of each branch, and
merging publishes both sites.

## History

**November 29, 2026: the site is set up.** The structure, styling, build and deploy setup, sign-in,
progress tracking, quizzes, questions, polls, glossary, references, admin page and home-screen app
are copied from the GEOG 491 textbook (itself built from GEOG 370's and GEOG 215's), with a UNC-palette
look (Clay top menu) and app icons made from the new cover. The Welcome, Syllabus and Course resources pages are
filled in from the GEOG 567 syllabus (Spring 2026 revision); the class schedule and deadlines on
Course resources are Spring 2026's and need updating for the next term. The five units each have a
stub chapter.
