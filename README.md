# AI-Native Solution Engineers — Showcase

The public-facing showcase site for portfolios from CSUMB Computing Talent Initiative (CTI) students.

Live site: _enable GitHub Pages on `main` / root to publish at https://profsathya.github.io/AI-Native-Solution-Engineers-Showcase/_

This repo is a single-file static site. `index.html` is the whole thing. There is no build step, no framework, no analytics.

## What this repo is

- **`index.html`** — the showcase. Hero, context, capability framework, portfolio index grid, reviewer prompt, student prompt, about, footer.
- **`CONTRIBUTING.md`** — the step-by-step PR-submission guide students follow when their portfolio is ready.
- **`.github/PULL_REQUEST_TEMPLATE.md`** — the checklist that auto-populates when a student opens a PR.

## Submitting a new portfolio (short form for maintainers)

A student opens a PR that adds one `<a class="portfolio-card">` block to the Portfolio Index section in `index.html`. The block needs:

- Student name
- Portfolio repo URL (GitHub Pages link, not the raw repo)
- Lane tag (e.g. `Data`, `Cybersecurity`, `AI`, `Cloud`, `Web`, `Health-Tech`)
- One-sentence summary of the problem they worked on

Example block:

```html
<a class="portfolio-card" href="https://janedoe.github.io/ai-native-portfolio/">
  <div class="portfolio-card__head">
    <h3 class="portfolio-card__name">Jane Doe</h3>
    <span class="portfolio-card__lane">Data</span>
  </div>
  <p class="portfolio-card__summary">Built a complaint-clustering tool for a regional clinic that surfaced the small group of patients driving most volume.</p>
  <span class="portfolio-card__link">View portfolio</span>
</a>
```

The full submission guide for students lives in [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## How review and merge works

1. Sathya checks the linked portfolio loads, has live demo + capability evidence + a "What I'd do differently" section, and meets the quality bar described in the template repo.
2. If anything is missing, Sathya leaves comments on the PR rather than merging — students iterate before they're added.
3. When the bar is cleared, Sathya merges and the new card goes live on the showcase.

## The portfolio template

Students should not start their portfolio from scratch. They use:

→ **[AI-Native-Solution-Engineer-Portfolio-Template](https://github.com/profsathya/AI-Native-Solution-Engineer-Portfolio-Template)**

The template is set up for "Use this template" on GitHub and includes the full section structure (Problem, Solution, Architecture & Decisions, Capability Evidence, What I'd Do Differently, Defense, Industry Feedback) plus a Quality Bar checklist students should self-grade against before opening a PR here.

## Capability framework

The framework these portfolios evidence is documented at:
**https://profsathya.github.io/Common-Curriculum/cst395/capabilities.html**

If anything in this repo's framing drifts from that page, that page wins.

## Maintainer

Dr. Sathya Narayanan — [snarayanan@csumb.edu](mailto:snarayanan@csumb.edu)

## License

Showcase content (the framing prose, the layout, the capability descriptions) © CSUMB CTI 2026. Linked student portfolios are owned by their respective authors under whatever license each student chooses for their own repo.
