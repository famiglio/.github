# Contributing to Famiglio

Thanks for helping the familiar. This guide applies to every repository in the [Famiglio](https://github.com/famiglio) organization. If a repository has its own `CONTRIBUTING.md`, that file takes precedence.

By taking part, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to help

- **Report a bug.** Open an issue with the steps to reproduce it, what you expected, and what happened instead. Include your Node.js, pnpm and package versions.
- **Suggest a feature.** Open an issue that explains the problem you want to solve before you write code. This avoids work on changes we can't accept.
- **Improve the docs.** Typos, unclear steps and missing examples are all worth a pull request.
- **Send code.** Pick an open issue, or open one first for anything larger than a small fix.

Do not report security vulnerabilities in public issues. Follow the [security policy](SECURITY.md).

## Set up your environment

You need:

- Node.js 26 or later
- pnpm (the version in the repository's `packageManager` field; run `corepack enable` to get it)

```sh
git clone https://github.com/famiglio/<repository>.git
cd <repository>
pnpm install   # installs dependencies and the Git hooks
```

## Make a change

1. Fork the repository and create a branch from `main`, for example `fix/eslint-import-order`.
2. Make your change. Keep each pull request focused on one thing.
3. Add or update tests for any change in behavior.
4. Update the README and docs when you change options or behavior.
5. Run the checks:

   ```sh
   pnpm build
   pnpm lint
   pnpm test
   ```

   `pnpm lint:fix` fixes what it can. If the spell checker flags a valid project word, add it to the repository's CSpell word list.

6. If the repository uses [Changesets](https://github.com/changesets/changesets) and users will notice your change, add one with `pnpm changeset`.

## Commit messages

We use [Conventional Commits](https://www.conventionalcommits.org/). The Git hooks check every commit message.

```text
<type>(<scope>): <short summary>
```

Common types are `feat`, `fix`, `docs`, `refactor`, `perf`, `test` and `chore`. In a monorepo, the scope is the package name, for example `fix(eslint-plugin): sort type imports first`.

Run `pnpm commit` for an interactive prompt that writes the message for you.

## Open a pull request

- Fill in the pull request template.
- Link the issue it resolves, for example `Closes #123`.
- Make sure the CI checks pass.
- Be ready to respond to review comments. A maintainer merges the pull request once it's approved.

## License

By contributing, you agree that your contributions are licensed under the license of the repository you contribute to. Unless a repository says otherwise, that is the [MIT License](LICENSE).
