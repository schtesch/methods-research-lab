# Methods Research Lab — website

Source for <https://lab.methods-research.org>, a single-page site for the
Methods Research Lab.

Built with [Quarto](https://quarto.org). Quarto is the only build dependency:
no Python, no R, no Node, no front-end framework. The page content comes from
three YAML files, so adding a project or a person does not mean touching layout
code.

## Repository contents

| Path | What it is |
| --- | --- |
| `index.qmd` | The whole site — one page |
| `data/projects.yml` | Current and planned projects, and every project link |
| `data/people.yml` | The core group, and collaborators per project |
| `data/related.yml` | External initiatives and resources |
| `_extensions/mrlab/lab/lab.lua` | Shortcodes that turn the YAML into HTML |
| `assets/lab.css` | All styling |
| `assets/` | Site mark, favicon, social card, project logos |
| `_quarto.yml` | Site config, SEO and social metadata |
| `partials/title-block.html` | Empty on purpose — suppresses Quarto's title block |
| `CNAME` | Records the site's hostname (see *Publishing*) |
| `.github/workflows/site.yml` | Builds the site; publishes it from `main` |
| `.github/workflows/external-links.yml` | Weekly check of every link |
| `docs/` | Build output. Not committed; GitHub Actions builds it. |

## Preview and render

```bash
quarto preview     # live preview at http://localhost:4321
quarto render      # one-shot build into docs/
```

That is the whole build. There is nothing to install beyond Quarto itself.

## Publishing

GitHub builds and publishes the site. Every push to `main` runs
`.github/workflows/site.yml`, which renders the site into `docs/` and hands it
to GitHub Pages. If a build fails, the previous version stays online. Do not
commit `docs/` or run `quarto publish gh-pages`.

Pull requests get the same build as a check, without publishing anything.
Merging into `main` publishes. To publish again without a change, open the
**Actions** tab, choose **Build and publish site** and click **Run workflow**.

In **Settings → Pages**:

| Setting | Value |
| --- | --- |
| Source | **GitHub Actions** |
| Custom domain | `lab.methods-research.org` |
| Enforce HTTPS | ticked |

GitHub keeps the custom domain in these settings. The `CNAME` file only
records the hostname.

### DNS

Cloudflare holds one DNS record for the site: `CNAME` `lab` →
`schtesch.github.io`, set to **DNS only** (grey cloud) so that GitHub can issue
and renew the HTTPS certificate.

If the Lab ever moves to an institutional site, point this DNS record at the new
host. The address stays ours either way.

## Link check

`.github/workflows/external-links.yml` builds the site and checks every link
on it each Monday. To check after changing links, open the **Actions** tab,
choose **External links** and click **Run workflow**. GitHub pauses scheduled
checks after 60 days without a push; the same page then offers
**Enable workflow**.

## Editing the site

### Projects — `data/projects.yml`

```yaml
- id: example
  name: "EXAMPLE"
  order: 5
  status: current          # current | planning
  logo: "assets/projects/example.svg"   # optional
  logo-alt: "EXAMPLE logo"
  description: >-
    One or two plain sentences.
  links:                   # omit entirely and the card shows no expander
    - group: "Visit"
      order: 1
      items:
        - text: "Project website"
          url: "https://example.org"
    - group: "Publications"
      order: 2
      items:
        - text: "Protocol, J Clin Epidemiol 2026"
          url: "https://doi.org/..."
```

- **Reorder projects:** change `order`. Lowest number first, within its own
  section. The numbers need not be consecutive.
- **Move something from planning to current:** change `status: planning` to
  `status: current` and give it an `order`. The page moves it between sections
  by itself — and a current project gets its own card, while planned items all
  share one.
- **Add a link:** add an item to an existing group, or add a whole group. The
  card counts the links for its "Links 13" label and lays the groups out itself.
  Group names are free text: `Visit`, `Publications`, `Used by`, `Download` and
  `In progress` are in use, but any label works.
- **No links at all:** leave `links` out and the card simply has no expander.
- **No logo yet:** leave `logo` empty and the card shows a plain monogram tile
  instead of a stand-in logo.

Cards sit side by side, so keep descriptions to a similar length or the row
looks ragged. Roughly 140 characters works well.

### People — `data/people.yml`

`members` is the core group: `name`, `university`, `order`, an optional
`role` (only the lead carries one), and optionally `linkedin`, `scholar` and
`orcid`. A profile link left empty is not shown.

`collaborator-groups` is one entry per project, keyed by that project's `id`
in `projects.yml` — not its display name, so renaming a project cannot orphan
its people. Each group holds a `people` list of `name`, `university` and
`order`, and renders inside that project's card behind its "Collaborators"
expander. Somebody who works on three projects appears three times; that is
intended. Their affiliation is repeated with them, so if one changes, update
every copy.

No photos, and no job titles beyond the lead.

### Related initiatives — `data/related.yml`

**Hidden for now.** The page no longer calls `{{< lab-related >}}` or
`{{< lab-projects planning >}}`, so neither this list nor the planned topics in
`projects.yml` appear. Both shortcodes still work: put them back in `index.qmd`
under their own headings to show the sections again.

`name`, `order`, `url`, `description`. They all render inside one small tinted
card with no logos, opening on click, so nothing external can be mistaken for a
Lab project. The section introduction identifies them as independently led;
each description explains what the resource helps researchers do.

### Talks and posters — `index.qmd`

Keep a short selection of conference contributions on the homepage, with
upcoming events first and past presentations in reverse date order. Use
absolute dates, link to programmes or presentation materials, and distinguish
conference dates from the date of an individual talk. Update upcoming entries
after the meeting. Add exact titles and presenters only when confirmed.

### Logos and assets

Everything lives in `assets/`, copied into this repository so the build never
depends on a sibling folder:

- `assets/logo.png` — the shared *methods research* mark, used as the site mark
- `assets/favicon.svg` — favicon
- `assets/social.jpg` — 1200×630 Open Graph preview
- `assets/projects/` — per-project marks

Prefer SVG where one exists. Give every logo real alt text via `logo-alt`.

### "Last updated"

The footer date is Quarto's native `date-modified: last-modified` in
`index.qmd`, formatted as `MMMM YYYY`. It is the modification time of
`index.qmd` at render time, which in CI is the time of the build. Deploying
updates it; nothing is edited by hand and there is no JavaScript involved.

## Conventions worth keeping

- Links to other sites need `{target="_blank" rel="noopener noreferrer"}`.
  Quarto's `link-external-newwindow` does not run under `minimal: true`, and the
  shortcodes already add these attributes themselves.
- No analytics, no tracking or cookie banner. A short talks and posters section
  highlights conference contributions; there is no general news or blog section.
- The University of Basel appears as a textual affiliation only — no logo and no
  corporate branding.
