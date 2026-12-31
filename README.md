# rwtemplate

The shared pkgdown template uses the rwhite.no colours, navigation bar and footer. A package inherits the design when it rebuilds its site with the updated template.

Articles use one reading column. Newsreader sets the title and prose. Source Sans 3 sets the notes and tables. IBM Plex Mono sets the code. The template numbers top-level sections when an article has several. Thin rules separate them. The source link and table of contents stay available.

Start the first paragraph with **What you’ll learn** and the learning goal. Follow it with any labelled lists of functions. Use a bold label and inline code for the names. The template puts the aim and the lists in a table. Only column headings receive shading. The article overview has no column headings. Without JavaScript, the original paragraphs remain visible.

## Use it in a package

1. Declare `rwtemplate` as a website dependency in the package's
   `DESCRIPTION`, as an **inline GitHub ref** (CI installs `Config/Needs/website`
   entries directly with pak, so a bare package name will *not* resolve):

   ```
   Config/Needs/website: raubreywhite/rwtemplate
   ```

2. Point the package's `_pkgdown.yml` at the template:

   ```yaml
   template:
     package: rwtemplate

   # keep your own url + reference: / articles: groups below
   ```

3. Rebuild: `pkgdown::build_site()`.

That's it — fonts, colours, navbar, and footer all come from here. Per-package
overrides still work: anything you set in your own `_pkgdown.yml` wins.

## Home-page hero

The home page uses a full-width hero band driven by params in the consuming
package's `_pkgdown.yml`:

```yaml
template:
  package: rwtemplate
  params:
    hero:
      overline: "R package · Cohort construction"
      title: "Build cohorts with provenance."
      lede: >
        A short one- or two-sentence pitch. <em>HTML is allowed</em> here.
      cta:
        primary:   { text: "Get started",          href: "articles/cohort.html" }
        secondary: { text: "Browse the reference →", href: "reference/index.html" }
```

Set no `hero:` and the page falls back to pkgdown's normal home. Below the hero,
author "What's inside" cards and an optional gallery in the package's `index.md`:

```markdown
<p class="rw-section">What's inside</p>

<div class="rw-cards">
<div class="rw-card"><div class="rw-card-num">01</div><h3>Title</h3><p>Blurb.</p></div>
<div class="rw-card"><div class="rw-card-num">02</div><h3>Title</h3><p>Blurb.</p></div>
<div class="rw-card"><div class="rw-card-num">03</div><h3>Title</h3><p>Blurb.</p></div>
</div>
```

## What's inside

```
inst/pkgdown/
  _pkgdown.yml              navbar + footer structure, fonts, palette + Bootstrap
                            variable overrides (template > bslib)
  extra.scss                custom CSS rules, added after Bootstrap
  templates/after-body.html     article overview table
  templates/content-home.html   full-width hero + content/sidebar home layout
```

## Editing the look

- **Colours / fonts / Bootstrap variables** → `_pkgdown.yml` (`template > bslib`).
- **Component styling** (hero, code blocks, reference index, footer strip) →
  `extra.scss` (the `$rw-*` tokens are defined at its top).
- **Packages menu / footer links** → `_pkgdown.yml` components.

## Article review

The shared workflow shows the [writeit checklist](https://github.com/raubreywhite/writeit/blob/main/skills/tutorial-writing/SKILL.md#review-checklist) in the summary of each package run. It records the source revision. If the checklist is unavailable, the summary links to the source and the job issues a warning.

Reviewers copy the checklist for each article and record evidence. A successful build leaves the editorial review open.

## Word limits

The shared workflow `.github/workflows/r-package.yml` fails when an article holds more than 2500 authored words, or a table cell holds more than 30. An article is an `.Rmd` or `.qmd` file in `vignettes/` whose name does not start with `_`. No input changes these limits.

To limit the words of other text files, set `word-limits` in the caller:

```yaml
    with:
      word-limits: |
        inst/templates/report.md: 900
```

[checkit](https://github.com/raubreywhite/checkit) holds the checks and the jobs, and `.github/workflows/r-package.yml` calls them. Change a check there. GitHub checks that each push that changes the package has a new version. `checkit::certify()` runs `R CMD check` on your computer, so that GitHub can skip it.

## Lineage

The component architecture is adapted from
[niphr/cstemplate](https://github.com/niphr/cstemplate) (the cs* family house
style), re-skinned end to end into the rwhite.no brand: warm ink and brand-red
in place of navy/coral, Newsreader + IBM Plex Mono in place of Spectral +
JetBrains Mono, and an `.rw-*` component namespace.
