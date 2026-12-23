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
- Project folder: `F:\Henry Blog` (no Git repository yet)

## Roadmap

Status key: `[ ]` not started · `[~]` in progress · `[x]` done

### Milestone 0: Foundations
- [ ] Understand how the stack fits together (static site generation, build vs. runtime)
- [ ] Set Git identity, initialize the repository, write `.gitignore`
- [ ] Learn the commit message convention (Conventional Commits)
- [ ] Create the GitHub repository and push the first commit

### Milestone 1: Astro skeleton
- [ ] Scaffold an Astro project with TypeScript (strict)
- [ ] Understand the project layout: `src/pages`, `src/components`, `src/layouts`, `public/`
- [ ] Build a base layout (`<head>`, metadata, navigation, footer)
- [ ] Create Home, About, Projects, and Blog pages
- [ ] Run the dev server and production build locally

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

### Stretch goals
- [ ] Search (Pagefind)
- [ ] View transitions
- [ ] Comments (giscus)
- [ ] Privacy-respecting analytics

## Concepts learned

_Add a short note in your own words when you finish each concept._

## Decisions log

| Date       | Decision | Reason |
| ---------- | -------- | ------ |
| 2026-12-22 | Use Astro static output on GitHub Pages | Free, fast, no server to secure |

## Session log

### 2026-12-22
- Wrote the roadmap and explained how the stack fits together.
- Next: Milestone 0, Git setup.
