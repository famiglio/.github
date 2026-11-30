<div align="center">

<img src="https://raw.githubusercontent.com/famiglio/.github/main/profile/logo.jpg" alt="Famiglio: a line-art raven in front of a violet rune circle" width="100%">

**Every craft needs a familiar.**
This one maintains your configs, scaffolds your repos, and keeps the lint demons away.

</div>

---

In the old stories, the familiar is the quiet helper at the practitioner's side. It knows the formulas by heart, has the ingredients ready before you ask, and keeps the workbench tidy.

Famiglio does the same for your code. It looks after the shared rules, prepares your new projects, and stays out of your way.

## 📖 The grimoire: [`spellbook`](https://github.com/famiglio/spellbook)

The book of shared rules, plus the CLI that casts them. It is a pnpm and Turborepo monorepo.

| Package                       | What it does                                                    |
| ----------------------------- | --------------------------------------------------------------- |
| `spellbookx` (`sbx`)          | The CLI. `sbx init` sets up the whole suite in a project.       |
| `@famiglio/eslint-plugin`     | ESLint flat configs for JavaScript, TypeScript, JSON and more.  |
| `@famiglio/prettier-config`   | Prettier rules and plugins, including Tailwind CSS and Astro.   |
| `@famiglio/typescript-config` | `tsconfig` presets for Node.js, React and web apps.             |
| `@famiglio/cspell-config`     | CSpell dictionaries for code and docs.                          |

## 📜 The formulas: templates

Start from a ready project instead of an empty folder.

| Repository                                                                 | Role         | What you get                                                  |
| -------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------- |
| [`template-single`](https://github.com/famiglio/template-single)     | The scroll   | A single-repo project with `spellbookx` already configured.   |
| [`template-monorepo`](https://github.com/famiglio/template-monorepo) | The tome     | Turborepo and pnpm workspaces, wired up with the whole suite. |

## ⚡ Summon it

```sh
npx spellbookx init
```

## 🤝 Join the coven

Issues and pull requests are welcome. Read the [Code of Conduct](https://github.com/famiglio/.github/blob/main/CODE_OF_CONDUCT.md) before you take part.

If the familiar saves you time, you can [feed it](https://github.com/sponsors/dcdavidev).
