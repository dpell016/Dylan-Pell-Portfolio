# Portfolio project — working notes

Engineering portfolio for Dylan Encarnacion Pell. Mechanical engineering student at UC
Riverside (B.S. expected March 2027), focused on liquid rocket propulsion and fluid
systems. Applying to aerospace and defense roles: Mach Industries, Anduril, Inversion,
Vast, Howmet.

## What this repo is

One content source generates two outputs:

- **Website** — `docs/`, a static site. Timeline on the index, one page per project.
- **PDF** — `Dylan_Pell_Portfolio.pdf`, generated from the same markdown.

Content lives in `content/projects/*.md`. Nothing about a project is duplicated anywhere
else. Add a file, rebuild, and both outputs update.

## Build

```bash
pip install -r requirements.txt      # first time
python3 build.py                     # website only
python3 build.py --pdf               # website + PDF
python3 build.py --serve             # build, then http://localhost:8000
```

If Playwright is unavailable, `build.py` still writes `docs/print.html`. Open it in a
browser and use Print > Save as PDF. Same result.

## Layout

```
content/projects/NN-slug.md   project content + frontmatter (the source of truth)
content/projects/_TEMPLATE.md copy this to start a new project
portfolio.yaml                name, contact, thesis, highlights, skills, PDF options
templates/                    Jinja2: base, _topbar, index, project (website); print (PDF)
assets/css/site.css           website design system
assets/css/style.css          PDF base styles (loaded only by print.html)
assets/css/print.css          PDF light-paper overrides on top of style.css
assets/fonts/                 self-hosted website fonts (Tinos, Space Grotesk)
assets/images/<slug>/         photos for that project
assets/vendor/katex/          vendored KaTeX (offline math, do not edit)
build.py                      the whole build
docs/                         generated output (safe to delete, regenerated)
```

## Adding a project

1. `cp content/projects/_TEMPLATE.md content/projects/07-thing.md`
2. Fill in the frontmatter. `slug` sets the URL, `order` sets position in the project
   table (low = top), `featured: true` includes it in the PDF, `tag` is the short
   P&ID-style ID (e.g. FS-03) shown on cards, the table, and the PDF. Add `did` and
   `outcome` (one short line each) for the front-page table, and `selected: true` only if
   it should replace one of the three top cards.
3. Write the body using the standard section order below.
4. Put photos in `assets/images/<slug>/` and list them under `images:` in frontmatter.
5. `python3 build.py --pdf`

## Section order for every project

Keep this consistent. It is the reason the portfolio reads as engineering rather than
as a gallery.

1. **The problem** — what needed solving and why it was not trivial
2. **Constraints** — budget, schedule, manufacturing capability, safety, team
3. **Design decisions** — the reasoning, with governing equations where they apply
4. **What I built** — the concrete deliverable
5. **Validation** — how it was proven, measurements against prediction
6. **What I would do differently** — honest retrospective; never omit this

## Writing conventions

- **No em dashes.** Dylan's preference across all his application materials. Use commas,
  periods, or colons.
- First person, plain and direct. Short sentences. No marketing voice.
- Written for a recruiter's quick scan (2026-12): about 100 to 250 words per project,
  bullets over paragraphs, `summary` is one sentence, constraints are 2 to 3 bullets.
  Lead each decision bullet with a bold claim, then the reason in one line.
- At most one or two equations per project, only where they drove a decision. Prefer
  inline math inside the bullet over display blocks.
- State the decision, then the reason, then the equation. Never an equation without the
  reason it mattered.
- Claim only what actually happened. Distinguish projected from realized results. The
  rocket and team won the competition; Dylan built the pressure vessel and feed system.
- Math: `$inline$` and `$$display$$`, rendered by KaTeX at page load.
- Cross-link projects with relative links, e.g. `[Project Poseidon](poseidon.html)`.

## Two hard rules

**Export control.** This is liquid rocket propulsion work. Before publishing new
propulsion design detail publicly, Dylan checks with Highlander Space Program leadership
or the faculty advisor. When in doubt, describe the engineering reasoning and omit
specific dimensions, pressures, and performance figures. Defense employers care that a
candidate understands this boundary.

**Proprietary information.** The SKDLA internship content must stay genericized. Never
add the supplier's identity, real cost figures, or internal process specifics. Describe
the methodology only.

## Design system

Website: void black, hairlines, one muted violet. Adopted 2026-12 at Dylan's request
(replaced the lime "precision instrument" look). Lives in `assets/css/site.css`.

- Canvas pure `#000`. Text `#fff` (titles, values) / `#c6c6c6` (body) / `#808080` (labels).
  Card borders 1px `#4d4d4d`, dividers `rgba(255,255,255,.09)`. No shadows, no gradients.
- One accent, dusk violet `#343755`: only the PDF pill button and the small "active" dot.
- Type: serif (Tinos, a Times metric clone) for names, headings and prose. Space Grotesk
  at 10 to 12px uppercase for labels, tags, nav. Both self-hosted in `assets/fonts/`.
- Radii: 12px cards, 5px ghost buttons, 500px pills. Nothing in between.
- Motion: opacity and color fades only, 0.3s ease.
- Front page is built for a 30-second recruiter scan: header with name, thesis, education,
  status and four highlight figures; three selected project cards; a table of every
  project; skills; contact. No hero art, no slogans.

The PDF is separate and unchanged: `print.html` loads `style.css` + `print.css` (light
paper, Inter, navy headings to match the resume). Do not link `site.css` from print.

### Where front-page content comes from

- `portfolio.yaml`: `thesis`, `education`, `availability`, `highlights` (the four
  figures), `skill_groups`. Every highlight and skill must already be true in a project.
- Project frontmatter: `did` and `outcome` (one short line each) fill the table and the
  cards; `selected: true` puts a project in the three top cards. `hero` is the card photo.
- Project pages pull section links from the markdown `##` headings automatically.

## Current state

Nine projects written: Clementine, Turbopump, Poseidon, sizing tool, SKDLA, drill jig,
COPV, FSAE upright, L'SPACE. Eight are in the PDF; L'SPACE is `featured: false`. The three
selected cards are Clementine, Turbopump, and Poseidon.

Every declared photo is in place. Turbopump, SKDLA, and L'SPACE have no photos declared
(Turbopump renders can go in `assets/images/turbopump/`). A missing file still degrades
gracefully: the site shows a dashed placeholder naming the path, and the PDF omits it.

Live at https://dpell016.github.io/Dylan-Pell-Portfolio/ (GitHub Pages from `docs/`). Any
push to source paths rebuilds the site and PDF in CI and commits `docs/` back, so pull
before pushing.

## Likely next steps

- Add Turbopump renders or hardware photos once they exist
- Fill `site_url` in `portfolio.yaml` if a custom domain is added, then rebuild `--pdf`
