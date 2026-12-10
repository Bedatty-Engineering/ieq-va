<table border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td><img src="https://github.com/Bedatty-Engineering.png" width="72" alt="Bedatty Engineering" /></td>
    <td><h1>ieq-va</h1></td>
  </tr>
</table>

[![Astro](https://img.shields.io/badge/Astro-5-BC52EE?logo=astro&logoColor=white)](https://astro.build/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Cloudflare Workers](https://img.shields.io/badge/hosting-Cloudflare_Workers-F38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)

Official institutional website for the 5th Quadrangular Gospel Church of Vila Arlindo, in Venâncio Aires, Rio Grande do Sul. It shares the church's story, service schedule, community groups, location, and visitor information through a fast, statically generated site.

## ✨ What the site includes

- 🏠 Home page with the church's values and schedule highlights.
- 📅 Agenda built from Markdown content collections.
- 👥 Community groups and their descriptions.
- 📍 Location, frequently asked questions, and local programming.
- 📖 About page with institutional history and values.
- 🔎 Shared page layout with SEO metadata and responsive navigation.

## 🧭 Request flow

```mermaid
flowchart LR
    V["🙋 Visitor"] --> P["📄 Astro page"]
    P --> C["🧩 Feature content and components"]
    C --> B["🏗️ Static HTML and assets"]
    B --> H["☁️ Cloudflare Workers static assets"]
```

The pages are rendered at build time. The current project is intentionally static: it has no authentication, backend routes, or event-processing logic.

## 🚀 Run locally

Requirements: Node.js 22.23.4 or newer and npm. Install dependencies and start Astro's development server:

```bash
npm ci
npm run dev
```

Astro prints the local URL, usually <http://localhost:4321>.

Build and preview the production output:

```bash
npm run build
npm run preview
```

`npm run build` is the main local acceptance check. The validation workflow also runs a Cloudflare deploy dry run and verifies the generated routes.

## ✍️ Update site content

Agenda, groups, and location programming are stored in Markdown under `src/content/`. Follow the matching `_template.md.txt` file when adding an entry; the content schemas in `src/content.config.ts` validate collection data during the build. Shared institutional copy and address details live in `src/features/institucional/content/siteContent.ts`.

Keep visitor-facing content in Portuguese and verify the built pages after changing copy, dates, or links. Do not add private visitor information or credentials to content files.

## 📁 Project layout

```text
src/
├── components/                 # Shared timeline and site chrome
├── content/                    # Markdown collections for groups, agenda, and location
├── features/                   # Page-specific content, types, and components
├── layouts/                    # Shared page shell and SEO metadata
├── pages/                      # Astro file-based routes
└── styles/                     # Tailwind layers and global styles
public/                         # Static images and public assets
```

## 📦 Releases

Stable releases are created from conventional commits merged into main. Release notes use emoji categories and credit the pull request author beside each change. See [GitHub Releases](https://github.com/Bedatty-Engineering/ieq-va/releases) for published versions.

## 🛠️ Development

- Keep the site statically generated and content-first.
- Use the existing Astro components, layouts, content collections, and Tailwind setup.
- Keep page-specific behavior in its feature area and shared presentation in `src/components/` or `src/layouts/`.
- Run `npm run build` before submitting changes.

See [AGENTS.md](./AGENTS.md) for repository-specific contribution rules and [`.github/workflows/validation.yml`](./.github/workflows/validation.yml) for CI checks.

---

<p align="center">
  <a href="https://github.com/Bedatty-Engineering"><strong>Bedatty Engineering</strong></a> — personal projects and experiments<br />
  <sub>Thank you for stopping by.</sub>
</p>
