# Project: Cybersecurity Portfolio & Technical Blog

A personal site for a cybersecurity portfolio and technical writing, built to learn modern web development.

## Stack

| Layer        | Technology            | Role                                              |
| ------------ | --------------------- | ------------------------------------------------- |
| Framework    | Astro                 | Builds the pages; outputs static HTML             |
| Language     | TypeScript            | Type checks your code and content schemas         |
| Styling      | Tailwind CSS          | Utility classes for styling                       |
| Content      | Markdown / MDX        | Blog posts and project write-ups                  |
| CI/CD        | GitHub Actions        | Builds and deploys on every push to `main`        |
| Hosting      | GitHub Pages          | Serves the static files                           |
| Domain       | is-a.dev              | Free subdomain pointing at GitHub Pages           |

## Environment (checked 2026-12-22)

- OS: Windows 11
- Node.js v24.19.0, npm 12.2.3, Git 2.55.0
- Project folder: `F:\Henry Blog`

## Roadmap

Status key: `[ ]` not started · `[~]` in progress · `[x]` done

### Milestone 0: Foundations
- [ ] Understand how the stack fits together (static site generation, build vs. runtime)
- [x] Set Git identity, initialize the repository, write `.gitignore`
- [x] Learn the commit message convention (Conventional Commits)
- [x] Create the GitHub repository and push the first commit

### Milestone 1: Astro skeleton
- [~] Understand package management (npm, `package.json`)
- [x] Scaffold an Astro project with TypeScript (strict)
- [~] Understand the project layout: `src/pages`, `src/components`, `src/layouts`, `public/`
- [~] Build a base layout (`<head>`, metadata, navigation, footer)
- [~] Create Home, About, Projects, and Blog pages
- [x] Run the dev server and production build locally

### Milestone 2: Styling with Tailwind
- [ ] Add Tailwind and understand utility-first CSS
- [ ] Define a design system: colors, fonts, spacing, dark theme
- [ ] Build a responsive layout (mobile first)
- [ ] Study the inspiration site and write down what you want to borrow

### Milestone 3: Content collections
- [ ] Learn Markdown frontmatter and MDX
- [ ] Define content collections with a typed schema (Zod)
- [ ] Build the blog index and dynamic post pages (`[slug].astro`)
- [ ] Add tags, dates, reading time, and drafts
- [ ] Code syntax highlighting for technical posts

### Milestone 4: Portfolio features
- [ ] Projects collection (write-ups, CTF solutions, tools)
- [ ] Reusable components (cards, callouts, tag lists)
- [ ] RSS feed and sitemap
- [ ] SEO metadata and Open Graph images

### Milestone 5: Deployment
- [ ] Learn how GitHub Actions workflows run
- [ ] Write a workflow that builds and deploys to GitHub Pages
- [ ] Pin action versions and set least-privilege permissions
- [ ] Verify the live site on `<username>.github.io`

### Milestone 6: Custom domain (is-a.dev)
- [ ] Learn DNS basics: A, AAAA, and CNAME records
- [ ] Submit a pull request to the is-a.dev register repository
- [ ] Configure the custom domain in GitHub Pages and enforce HTTPS

### Milestone 7: Security & quality hardening
- [ ] Content Security Policy and other security headers (what is and isn't possible on GitHub Pages)
- [ ] Dependabot for dependency updates; `npm audit`
- [ ] Linting and formatting (ESLint, Prettier) run in CI
- [ ] Accessibility and Lighthouse audit
- [ ] Never commit secrets; review what's public

### Content to write
- [ ] SCARE CTF write-up
- [ ] Purple v Purple write-up
- [ ] Pi-hole homelab
- [ ] Wazuh project
- [ ] CyberForce tryout experience

### Stretch goals
- [ ] Search (Pagefind)
- [ ] View transitions
- [ ] Comments (giscus)
- [ ] Privacy-respecting analytics

## Concepts learned

_Add a short note in your own words when you finish each concept._

- Git flow: working directory, staging area, repository
- Reviewing changes with `git diff` and `git show`
- `.gitignore`: ignoring a specific untracked file
- Remotes, `origin`, and pushing with an upstream branch
- Conventional Commits: lowercase type, colon, short description
- File-based routing: each file in `src/pages` becomes a page
- Frontmatter runs at build time; only the resulting HTML reaches visitors

### Needs review
- Lockfile vs. `node_modules/`: explained, not yet answered in my own words
- Layouts and `<slot />`: page content goes directly in `<body>`, not inside a heading
- Props: the page sends `title="..."`, the layout receives it with `Astro.props` and prints `{title}` (Claude finished this step, so practice it again)

## Problems and solutions

- `.gitignore` missed `.env.local` and `.env.development`. Solution: ignore `.env.*` and allow only `.env.example`.

### Open: 5 `npm audit` vulnerabilities (checked 2026-12-22, astro 7.5.3)
- Source: `css-what` and `domutils`, pulled in through `astro → svgo → css-select`.
- Risk: low. They run at build time on input I control; visitors only get static files.
- Do not run `npm audit fix --force`: it downgrades Astro to 5.15.9.
- Recheck every few weeks and before the first deploy: `npm update`, then `npm audit`.
- Reassess if I use untrusted SVGs, switch to server rendering, or `npm audit` reports something new.

## Decisions log

| Date       | Decision | Reason |
| ---------- | -------- | ------ |
| 2026-12-22 | Use Astro static output on GitHub Pages | Free, fast, no server to secure |
| 2026-12-22 | Name the repository `henry116.github.io` | GitHub Pages serves the site at the root address |
| 2026-12-22 | Keep `CLAUDE.md` local, ignored by Git | Personal tool instructions, not part of the site |
| 2026-12-22 | Track progress in `PROJECT.md` only | One file for the roadmap and progress; replaces `PROGRESS.md` |

## Session log

### 2026-12-22
- Wrote the roadmap and explained how the stack fits together.
- Set up Git, improved `.gitignore`, created the GitHub repository and pushed `main`.
- Scaffolded the minimal Astro starter and moved it into this repository (dependencies not installed yet). Kept the existing `.gitignore`.
- Merged `PROGRESS.md` into this file.
- Committed the starter files.
- Ran `npm install` (185 packages) and triaged the audit warnings (see Problems and solutions).
- Committed the lockfile and ran the dev server; the starter page loads at `localhost:4321`.
- Edited the homepage: a frontmatter variable used in `<title>` and `<h1>`.
- Committed the homepage. Created `src/layouts/BaseLayout.astro` and `src/pages/about.astro`, which uses it with a `title` prop.
- Next: commit any remaining changes, then move `index.astro` onto `BaseLayout` myself (props and slot practice).
- After that: add About page content, then a navigation bar component.
- Later: rewrite `README.md`, rename `astro-starter` in `package.json`.
