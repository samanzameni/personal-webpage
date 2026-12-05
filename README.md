# Saman Zameni — Academic Website

Personal academic website of Saman Zameni, covering research, publications, education, professional experience, skills and contact information.

**Live website:** [samanzameni.pages.dev](https://samanzameni.pages.dev/) · [Publications](https://samanzameni.pages.dev/publications) · [Research & Projects](https://samanzameni.pages.dev/classroom-projects)

## Research interests

- Location privacy and differential privacy in geolocation database-assisted spectrum sharing
- Risk-controlled privacy leakage auditing, conformal and selective prediction, and statistical risk control
- Hierarchical clustering, dendrogram stopping rules, and cluster-count selection
- Machine learning and statistical simulation

## Publications and manuscripts

### Published journal articles

- **Inference-Based Localization Attacks on Primary Users in Geolocation Database-Assisted Spectrum Sharing** — *Ad Hoc Networks*, vol. 195, 104465 (2027). [DOI](https://doi.org/10.1016/j.adhoc.2026.104465) · [Code and data](https://doi.org/10.5281/zenodo.23060444)

### Manuscripts under review

- **Where to Cut the Dendrogram? A Neutral Comparison of Stopping Rules, Including the Case of No Cluster Structure** — Submitted to *Communications in Statistics - Simulation and Computation*.
- **Response-Level Differential Privacy for Geo-Location Databases: Power Cost, Coalition Limits and Comparison with Input Perturbation** — Submitted to *Computer Networks*.
- **Beyond Posterior Concentration: Risk-Controlled Privacy Leakage Auditing in Geolocation Database-Assisted Spectrum Sharing—A Controlled Simulation Study** — Submitted to *Journal of Information Security and Applications*.

Full author lists, abstracts, keywords and graphical abstracts are available on the [Publications page](https://samanzameni.pages.dev/publications). Manuscripts under review are not presented as published articles.

## Academic profiles

- [Google Scholar](https://scholar.google.com/citations?user=F9tKc8oAAAAJ&hl=en)
- [ORCID](https://orcid.org/0009-0006-8774-6391)
- [GitHub](https://github.com/samanzameni)

## Technology stack

Angular 17, TypeScript, SCSS and Bootstrap 5. The site is built as a client-side single-page application.

## Local development

```bash
npm ci
npm start
```

Open `http://localhost:4200/`.

## Production build

```bash
npm run build
```

The production assets are generated in `dist/personal-webpage/browser`.

## Unit tests

```bash
npm test
```

The project uses Karma and Jasmine.

## Deployment

The site is hosted on Cloudflare. Build command: `npm run build`. Static output directory: `dist/personal-webpage/browser`. The repository also includes `wrangler.jsonc` for static-assets deployment with single-page application routing.

## Updating academic content

- Publications: `src/app/feature/pages/publications/publications.component.html`
- Graphical abstracts: `src/assets/images/`
- About and research interests: `src/app/feature/pages/introduction/introduction.component.html`
- Research and projects: `src/app/feature/pages/classroom-projects/classroom-projects.component.html`
- Page title and description: `src/index.html`
