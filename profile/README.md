<div align="center">

<img src="https://raw.githubusercontent.com/famiglio/.github/main/profile/logo.jpg" alt="Famiglio: a line-art raven in front of a violet rune circle" width="100%">

**Every craft needs a familiar.**
This one maintains your configs, scaffolds your repos, and keeps the lint demons away.

</div>

---

In the old stories, the familiar is the quiet helper at the practitioner's side. It knows the formulas by heart, has the ingredients ready before you ask, and keeps the workbench tidy.

Famiglio does the same for your code. It looks after the shared rules, prepares your new projects, and stays out of your way.

## 📖 The grimoire: [`spellbook`](https://github.com/famiglio/spellbook)

The book of shared rules, plus the CLIs that cast them. It is a pnpm and Turborepo monorepo.

| Package                         | What it does                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------ |
| `@famiglio/sbx`                 | The `spellbookx` (`sbx`) CLI. `sbx init` sets up the configs in a project.           |
| `@famiglio/eslint-plugin`       | ESLint flat configs for JavaScript, TypeScript, JSON, Markdown, CSS, shell and more. |
| `@famiglio/prettier-config`     | Prettier rules and plugins, with configs for Astro, Svelte, Tailwind CSS and more.   |
| `@famiglio/typescript-config`   | `tsconfig` presets for Node.js, React, Vite, Next.js, Astro and more.                |
| `@famiglio/cspell-config`       | CSpell configuration for code and docs in five languages.                            |
| `@famiglio/commitlint-config`   | Commitlint rules for Conventional Commits with workspace package scopes.             |
| `@famiglio/cz-config`           | czg prompt for writing Conventional Commits with workspace package scopes.           |
| `@famiglio/editorconfig`        | EditorConfig file with the indentation and line rules of the spellbook configs.      |
| `@famiglio/vscode-config`       | VS Code settings and extension recommendations for the spellbook configs.            |
| `@famiglio/vuoto`               | The `vuoto` CLI: finds and fixes invisible and unusual Unicode whitespace.           |
| `@famiglio/eslint-plugin-vuoto` | ESLint rules that report and fix invisible and unusual Unicode whitespace.           |
| `@famiglio/drpx`                | The `drpx` CLI: versions, tags and publishes packages to npm and JSR.                |
| `@famiglio/shared-spells`       | Shared ignore patterns, import groups, commit types and workspace discovery.         |

## 📜 The formulas: templates

Start from a ready project instead of an empty folder.

| Repository                                                           | Role       | What you get                                                  |
| -------------------------------------------------------------------- | ---------- | ------------------------------------------------------------- |
| [`template-single`](https://github.com/famiglio/template-single)     | The scroll | A single-repo project with `spellbookx` already configured.   |
| [`template-monorepo`](https://github.com/famiglio/template-monorepo) | The tome   | Turborepo and pnpm workspaces, wired up with the whole suite. |

## ⚡ Summon it

```sh
npx @famiglio/sbx init
```

## 🤝 Join the coven

Issues and pull requests are welcome. Read the [Code of Conduct](https://github.com/famiglio/.github/blob/main/CODE_OF_CONDUCT.md) before you take part.

If the familiar saves you time, you can [feed it](https://github.com/sponsors/dcdavidev).
