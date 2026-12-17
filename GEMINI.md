# Ben Weston GitHub Profile (`benweston`) - Agent Instructions

## Project Overview

This repository is the special GitHub profile repository for Ben Weston   
(`github.com/benweston/benweston`). Its root `README.md` renders directly on   
the GitHub profile page alongside curated learning and course catalogues in   
`courses/` and repository visual assets in `assets/`.   

---

## Core Engineering Focus & Identity Alignment

Profile copy and personal-identity messaging align with Ben Weston's   
four-layer engineering progression (consistent with `benweston.site`):   

1. **Shell, Python & Tooling:** Mastering Bash, shell languages, and Python   
   as core enabling skills for fast, reproducible environments, custom CLI   
   utilities, and automated workflows.   
2. **Machine Learning & Foundations:** Building mathematical foundations   
   across linear algebra, multivariable calculus, probability, statistics,   
   and optimisation, alongside hands-on work with Jupyter, NumPy, pandas,   
   Matplotlib, Scikit-learn, and PyTorch.   
3. **Local AI & Compute Architecture:** State-of-the-art local agentic   
   workflows with OpenCode and Ollama on NVIDIA RTX Pro GPUs, alongside   
   hardware R&D into multi-node NVIDIA DGX Spark clusters over 200G/400G   
   MikroTik QSFP-DD fabrics.   
4. **Frontier Agentic Engineering:** Pairing agentic development harnesses   
   with the latest frontier models for complex systems architecture, rapid   
   prototyping, and software delivery.   

> [!NOTE]
> **Identity Scope:** Retire legacy Linux system administration and `DevEx`   
> branding from personal-identity copy. Factual certification badges and   
> historical course records remain accurate and intact.   

---

## Directory Structure

```text
benweston/
├── assets/                       # Repository visual & static assets
│   ├── banners/                  # Profile & repository header banners
│   │   ├── README.md             # Banners directory documentation
│   │   ├── main-banner.png       # Primary profile header banner
│   │   └── sub-banner.png        # Slim full-width banner for sub-pages
│   ├── diagrams/                 # Architecture, UML & ERD diagrams
│   │   └── README.md             # Diagrams directory documentation
│   ├── icons/                    # Certification badges & iconography
│   │   ├── README.md             # Icons directory documentation
│   │   ├── courses.svg           # Courses section vector icon
│   │   └── *.png                 # Certification digital badge assets
│   ├── misc/                     # Miscellaneous static images
│   │   └── README.md             # Misc assets directory documentation
│   ├── screenshots/              # UI & CLI screenshots
│   │   └── README.md             # Screenshots directory documentation
│   └── README.md                 # Assets directory documentation
├── courses/                      # Curated course & certificate catalogues
│   ├── courses.md                # Top-level courses index page
│   ├── google-cloud.md           # Google Cloud course catalogue
│   ├── linux.md                  # Linux & Bash course catalogue
│   └── terraform.md              # Terraform course catalogue
├── .gitignore                    # Editor, OS, SSH & tooling ignore rules
├── AGENTS.md                     # Symlink to GEMINI.md for compatibility
├── GEMINI.md                     # Canonical agent instructions & standards
├── LICENSE                       # MIT License terms & copyright notice
└── README.md                     # GitHub profile landing page
```

---

## Repository Contents & Conventions

| Path | Purpose |
| :--- | :------ |
| `README.md` | Public GitHub profile (banner, bio, badges, courses, licence) |
| `courses/courses.md` | Top-level index linking to topic course catalogues |
| `courses/*.md` | Per-topic course lists grouped by learning provider |
| `assets/**` | Banners, certification badges, icons, and subdir READMEs |

### Profile (`README.md`) Conventions

- **Header & Layout:** Open with the profile banner linking to   
  `https://github.com/benweston`, followed by concise profile identity,   
  certification badges, courses entry point, and licence attributions.   
- **Certification Badges:** Link each badge in `assets/icons/` to its   
  verifiable Credly public URL with explicit `width`, `height`, and   
  descriptive `alt` attributes.   
- **Attribution Integrity:** Keep MIT Licence references and third-party   
  badge/media notices (LPI, HashiCorp, Google Cloud, Unsplash, SVG Repo)   
  accurate whenever assets are added or updated.   

### Course Catalogue (`courses/`) Conventions

- **Provider Grouping:** Organise each topic file under `### <Provider>`   
  headings (e.g. `Coursera`, `QA`, `Pluralsight`, `Udemy`, `edX`,   
  `Google Skills`).   
- **Table Structure:** Wrap each two-column `| Course | Certificate |`   
  table in a `<div align="justify">` block. Place multi-course   
  specialisations or professional certificates in their own table block   
  with the parent credential bolded on the first row.   
- **Status Values:** Use `**QUEUED**` for planned courses, a linked   
  credential for completed courses, and `**_COMING SOON..._**` for   
  unpopulated provider sections.   
- **External Titles:** Preserve verbatim third-party course titles as   
  published by the provider, even where they use US English or legacy   
  vendor acronyms.   

### Visual Assets (`assets/`) Conventions

- Store static media in the appropriate typed subdirectory (`banners/`,   
  `diagrams/`, `icons/`, `misc/`, `screenshots/`).   
- Keep each subdirectory `README.md` aligned with the standard banner and   
  concise blockquote description.   

---

## Commit Message Specification (Conventional Commits v1.0.0)

All commit messages in this repository MUST strictly follow the   
[Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)   
specification.   

```text
<type>[optional (<scope>)][optional !]: <description>

[optional body]

[optional footer(s)]
```

### Standard Types

| Type | Purpose | SemVer |
| :--- | :------ | :----- |
| `feat` | New profile section, course topic, or capability | `MINOR` |
| `fix` | Broken link, badge rendering, or content defect fix | `PATCH` |
| `docs` | Documentation updates (`README.md`, `GEMINI.md`, subdirs) | None |
| `refactor` | Structural reorganisation with no content change | None |
| `perf` | Asset or rendering optimisation | `PATCH` |
| `style` | Non-functional formatting or whitespace adjustments | None |
| `build` | Build or repository tooling configuration changes | None |
| `ci` | GitHub Actions workflow changes (`.github/workflows/`) | None |
| `chore` | Routine maintenance or releases (`chore(release)`) | None |
| `test` | Adding or updating automated validation checks | None |
| `revert` | Reverts a previous commit | Varies |

### Formatting Rules

- **Header Format:** Keep the summary concise (aim for `<= 72` characters),   
  use imperative lowercase mood, and omit a trailing full stop (e.g.   
  `feat(courses): add machine learning catalogue`).   
- **Scopes:** Use concise lowercase scopes reflecting the affected area   
  where helpful (e.g. `profile`, `certs`, `courses`, `assets`, `docs`,   
  `ci`, `release`).   
- **Breaking Changes:** Correlate with `MAJOR` in SemVer. Mark breaking   
  changes with `!` before the colon and/or a `BREAKING CHANGE: <detail>`   
  footer.   
- **Body & Footers:** Separate optional multi-line bodies and Git trailers   
  from the header with a blank line.   

---

## Release Workflow

When cutting a release (standardised on the `sublime-font-checks`   
convention):   

1. **Commit Verified Changes (with explicit user consent):**   
   ```bash
   git add .
   git commit -m "chore(release): prepare release v<x.y.z>"
   git push origin main
   ```
2. **Create & Push Annotated Tag:**   
   ```bash
   git tag -a v<x.y.z> -m "Release v<x.y.z> - <Title>"
   git push origin v<x.y.z>
   ```
3. **Publish GitHub Release:**   
   Create a release from the tag on GitHub with structured notes:   
   - `## Highlights`   
   - `## Key Focus Areas`   
   - `## Next Steps`   

---

## Editorial Standards & Agent Guardrails

- **Git, Release & Ticket Closure Consent (CRITICAL):** Agents **must   
  never** execute `git commit`, `git push`, `git tag`, or close GitHub   
  issues (including using `closes #<n>` in commit messages) without   
  explicit prior instruction and consent from the user for that specific   
  action. Because `main` directly drives the live GitHub profile page, all   
  work must remain in the local working tree unless explicitly instructed   
  otherwise.   
- **Conventional Commits:** All proposed or executed commit messages MUST   
  conform to the Conventional Commits v1.0.0 specification defined above.   
- **Language & Locale:** Standardise on British English (`en-GB`) for all   
  original copy, documentation, and headings (e.g. *optimised*,   
  *synchronised*, *categorise*, *analyse*, *colour*). Avoid em dashes in   
  new or revised profile copy.   
- **Google Cloud Naming:** Use "Google Cloud", never "Google Cloud   
  Platform" or "GCP", in original copy and headings (verbatim third-party   
  course titles remain as published).   
- **Accessibility & GitHub Rendering:** Keep embedded HTML compatible with   
  GitHub's Markdown sanitiser, provide descriptive `alt` attributes on all   
  images and badges, and verify that all links and anchors resolve cleanly.   
- **Asset Boundaries:** Never overwrite, delete, or relocate binary files   
  in `assets/` (e.g. `main-banner.png`, badge PNGs/SVGs) without explicit   
  user instruction.   
- **Privacy & Security:** Never include personal email addresses, access   
  tokens, or sensitive credentials in public-facing documentation, profile   
  copy, commit messages, or instruction files. Use generic role titles   
  where needed (e.g. *Project Owner*, *Repository Administrator*).   
- **Documentation & Attribution Preservation:** Maintain documentation   
  integrity. Keep `LICENSE`, existing headers, and third-party attribution   
  notices intact unless refactoring is explicitly requested.   
- **Markdown 80-Column Line Width & Hard Line Breaks:** Across all Markdown   
  files, documentation, and GitHub issue/release bodies (except `README.md`   
  and course tables; see exceptions below):   
  - Enforce hard line breaks at a maximum width of **80 characters** per   
    line (including tables, diagrams, and code blocks; place long   
    unbreakable links on dedicated bullet lines where possible).   
  - Explicitly enforce line endings on all non-heading, non-table, and   
    non-code-block text lines (including paragraphs, list items, and   
    blockquotes) by appending **3 trailing spaces** (`   `) at the end of   
    each line (so visible text is `<= 77` characters plus `3` trailing   
    spaces).   
  - **`README.md` & Course Table Exceptions:** Repository `README.md` files   
    (`README.md` and `**/README.md`) wrap prose, lists, blockquotes, and   
    tables in `<div align="justify">` blocks (without `---` section   
    dividers) and keep each paragraph or list item on a single unwrapped   
    line ending with `3` trailing spaces (`   `) so GitHub renders   
    full-width justification cleanly. Course catalogues (`courses/*.md`)   
    likewise keep `<div align="justify">` table rows unwrapped so long   
    course URLs remain intact. Fenced code blocks still remain `<= 80`   
    characters per line.   

---

## Standardised Issue & Ticket Specification

All issues, content updates, and project board cards MUST strictly follow   
the exact 4-section structure below (wrapped at `<= 80` characters with   
3 trailing spaces at the end of every non-heading/non-code line). No   
deviations or ad-hoc formats are permitted. Acceptance criteria represent   
hard requirements that must be verified prior to promoting work to Done.   

```markdown
### Overview

[Concise 1-2 sentence statement of purpose, context, and outcome]   

### Requirements & Scope

1. **[Area 1]:** [Specific profile, course, or asset deliverable]   
2. **[Area 2]:** [Specific deliverable or documentation update]   
3. **[Area 3]:**   
   - **[Sub-item A]:** [Details]   
   - **[Sub-item B]:** [Details]   
4. **[Area 4]:** [Verification or rendering check]   

### Technical Considerations

- [GitHub Flavoured Markdown / HTML sanitiser rendering constraints]   
- [Asset preservation, attribution, and link integrity requirements]   
- [Standards compliance (e.g. en-GB, Google Cloud naming, 80-col rules)]   

---

### Acceptance Criteria

- [ ] [Verifiable content, link, or asset check 1]   
- [ ] [Verifiable rendering or formatting check 2]   
- [ ] All Markdown formatting and `en-GB` standards verified cleanly.   
- [ ] No unintended modifications to existing assets or attributions.   
```
