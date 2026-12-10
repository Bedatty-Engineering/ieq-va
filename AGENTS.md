<table border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td><img src="https://github.com/Bedatty-Engineering.png" width="72" alt="Bedatty Engineering" /></td>
    <td><h1>ieq-va agent guide</h1></td>
  </tr>
</table>

Instructions for coding agents working on the institutional website for the 5th Quadrangular Gospel Church of Vila Arlindo.

## Project boundaries

- Keep the site statically generated and content-first.
- Do not add authentication, backend routes, event-processing logic, or client-side frameworks unless the project owner explicitly changes the scope.
- Keep page-specific content and behavior within the matching `src/features/` area; shared page chrome belongs in `src/components/` and `src/layouts/`.
- Keep visitor-facing site content in Portuguese. Keep source identifiers, code comments, and developer documentation in English.
- Do not add private visitor information, credentials, or unpublished pastoral data to the repository.

## Architecture and content

- Astro pages in `src/pages/` provide the routes: home, agenda, groups, location, and about.
- Use the existing `BaseLayout.astro` for the page shell and SEO metadata.
- Content collections are defined in `src/content.config.ts`; follow their schemas and the matching `_template.md.txt` files when editing Markdown under `src/content/`.
- Shared institutional copy, address, schedule highlights, and history live in `src/features/institucional/content/siteContent.ts`.
- Type Astro component props explicitly with `interface Props`.
- Use Tailwind utilities for layout and spacing. Prefer semantic reusable classes from `src/styles/global.css` for recurring patterns.
- Preserve the warm, minimal, church-friendly visual language and responsive behavior.

## README standard

Keep `README.md` useful to a new contributor: state the repository's purpose, current capabilities, local setup and build commands, content-editing guidance, and a compact project map. Keep claims aligned with the current static Astro implementation. Include a Mermaid diagram only when it clarifies the visitor/build flow; use relevant emojis in its node labels. Update the README when routes, tooling, or content workflows change.

## Validation

```bash
npm ci
npm run build
```

`npm run build` is the main acceptance gate and checks content schemas as part of Astro's build. The repository validation workflow also performs a Wrangler deploy dry run and verifies the generated routes. Do not claim those remote checks passed based only on a local build.

## Repository maintenance

- Keep changes within the requested feature and preserve existing content and workflows.
- Do not change Cloudflare deployment settings or introduce infrastructure beyond this static site without explicit approval.
- The validation workflow is repository-specific: preserve its build, Wrangler dry-run, and generated-route checks when adjusting CI.
- The secrets scan is also a repository-specific workflow; keep it enabled for pull requests to `main` and manual runs.

## README footer

- End the repository README with the shared Bedatty Engineering footer from [the organization README](https://github.com/Bedatty-Engineering/.github/blob/main/README.md). Keep it identical across repositories.
- Do not add a separate `Credits` section just to repeat Bedatty Engineering ownership or maintainer attribution. Keep license and copyright notices in their own section.

## Workflow naming

- Put repository maintenance in `.github/workflows/routine.yml`, including labels, stale item handling, merged-branch cleanup, and manual backmerge when the repository uses backmerge lanes.
- Keep this file as a thin caller of `modules-hub` at the repository tier.
- Do not name consumer workflows `self-*`; that prefix is reserved for `modules-hub` internal entrypoints. Name other workflows after their purpose.


## Release workflow

- Keep stable semantic release and changelog handling together in .github/workflows/release.yml, calling modules-hub reusable workflows at tier-1.
- Enable the shared Node.js build in that release workflow when package.json defines a production build; keep the Node version explicit.
- Use conventional commit messages. Release notes use emoji categories and credit the pull request author beside each change.
- Keep pull request auto-approval as a job in .github/workflows/validate.yml; do not create a separate auto-approval workflow.
