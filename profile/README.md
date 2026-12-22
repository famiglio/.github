<div align="center">

<img src="https://raw.githubusercontent.com/famiglio/.github/main/profile/banner.jpg" alt="famiglio: a violet and cyan crow with spread wings, next to the name famiglio and the words &quot;Every craft needs a familiar.&quot;" width="100%">

This familiar keeps your standards, maintains your configs, and keeps the lint demons away.

</div>

---

In the old stories, the familiar, _famiglio_ in Italian, is the quiet helper at the witch's side. It knows the formulas by heart, has the ingredients ready before you ask, and keeps the workbench tidy.

An AI agent is the same to a developer. Famiglio teaches these familiars their craft, gives them the tools they work with, and stays out of your way.

## 🔮 The familiars

|                                                                                                                                                       | Repository                                             | What it does                                                                                                                                              |
| :---------------------------------------------------------------------------------------------------------------------------------------------------: | ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    <img src="https://raw.githubusercontent.com/famiglio/.github/main/assets/cat.jpeg" alt="A glowing cat with a star on its forehead" width="64">     | [**rede**](https://github.com/famiglio/rede)           | Counsel for humans and agents. The Famiglio standards, and the skills that apply them, as a plugin for Claude Code, Codex, Copilot CLI and other agents.  |
| <img src="https://raw.githubusercontent.com/famiglio/.github/main/assets/spellbook.jpeg" alt="A glowing open spellbook with curly braces" width="64"> | [**spellbook**](https://github.com/famiglio/spellbook) | The grimoire. Shared `@famiglio/*` configs for ESLint, Prettier, TypeScript, CSpell, Commitlint, Git and editors.                                         |
|               <img src="https://raw.githubusercontent.com/famiglio/.github/main/assets/owl.jpeg" alt="A green and gold owl" width="64">               | [**cantrips**](https://github.com/famiglio/cantrips)   | Minor spells for your CI/CD pipelines. Reusable GitHub Actions for the Famiglio repositories.                                                             |
|    <img src="https://raw.githubusercontent.com/famiglio/.github/main/assets/phoenix.jpeg" alt="An orange phoenix inside a rune circle" width="64">    | [**rites**](https://github.com/famiglio/rites)         | Reusable rituals. The `rites` CLI checks and syncs versions, configs, skills and standards, and starts releases.                                          |
|    <img src="https://raw.githubusercontent.com/famiglio/.github/main/assets/herald.jpeg" alt="A neon bird that blows a golden trumpet" width="64">    | [**herald**](https://github.com/famiglio/herald)       | The familiar who carries your release tokens. Short-lived GitHub App tokens for a workflow, from its OIDC identity, with no stored secret. _In progress._ |
|                                                                                                                                                       | [**famiglio**](https://github.com/famiglio/famiglio)   | Your terminal familiar. A CLI that adopts the rede standards and configures the tools of a repository. _In progress._                                     |
|                                                                                                                                                       | [**vuoto**](https://github.com/famiglio/vuoto)         | Cut the noise, clean the void. A CLI and an ESLint plugin that find and fix invisible and unusual Unicode whitespace.                                     |

## 📜 The formula: [`starter`](https://github.com/famiglio/starter)

Start from a ready repository instead of an empty folder. The template has the basic files of the standards from the first commit, in any language.

```sh
gh repo create "<owner>/<name>" --private --template famiglio/starter --clone
```

## ⚡ Summon it

Teach your agent the Famiglio standards. For Claude Code:

```sh
claude plugin install rede --marketplace famiglio/rede
```

The [rede README](https://github.com/famiglio/rede#use-them-in-your-project) shows the steps for the other agents.

## 🤝 Join the coven

Issues and pull requests are welcome. Read the [Code of Conduct](https://github.com/famiglio/.github/blob/main/CODE_OF_CONDUCT.md) before you take part.

If the familiar saves you time, you can [feed it](https://github.com/sponsors/dcdavidev).
