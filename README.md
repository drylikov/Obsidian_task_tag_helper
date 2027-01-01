# Tasks Tag Helper

<p>
  <a href="https://github.com/drylikov/Obsidian_task_tag_helper/actions/workflows/ci.yml">
    <img src="https://github.com/drylikov/Obsidian_task_tag_helper/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
  </a>
  <a href="https://obsidian.md/">
    <img src="https://img.shields.io/badge/Obsidian-1.5.12+-7C3AED.svg?logo=obsidian&logoColor=white" alt="Obsidian: 1.5.12+" />
  </a>
  <a href="https://www.typescriptlang.org/">
    <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6.svg?logo=typescript&logoColor=white" alt="TypeScript: 5.9" />
  </a>
  <a href="https://vitest.dev/">
    <img src="https://img.shields.io/badge/Tested_with-Vitest-6E9F18.svg?logo=vitest&logoColor=white" alt="Tested with Vitest" />
  </a>
</p>

Manage tags on unchecked tasks across your Obsidian vault.

## Development

1. Run `npm install`.
2. Run `npm run dev` to rebuild the root `main.js` on change for local vault development.
3. Reload Obsidian after each rebuild.

## Install into a vault

```bash
npm run install:vault -- /path/to/your/vault
```

The install script runs the production build first, then copies `dist/main.js`, `dist/manifest.json`, and `dist/styles.css` into `.obsidian/plugins/Obsidian_task_tags_helper/` inside the given vault.

## Quality checks

- `npm run lint`
- `npm run typecheck`
- `npm run test`
- `npm run build`
- `npm run check`

## Build output

- `npm run build` creates `dist/`.
- `dist/` contains `main.js`, `manifest.json`, and `styles.css`.
- Copy or symlink the contents of `dist/` into your Obsidian plugin folder when packaging or installing outside the repo.

## Release

1. Update `manifest.json.minAppVersion` if compatibility changes.
2. Run `npm version patch`, `npm version minor`, or `npm version major`.
3. Attach the contents of `dist/` to the GitHub release.

## Repository

- Repo: [https://github.com/drylikov/Obsidian_task_tag_helper](https://github.com/drylikov/Obsidian_task_tag_helper)

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
