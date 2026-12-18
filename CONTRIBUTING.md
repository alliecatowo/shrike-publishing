# Contributing

Thanks for wanting to help. Here is the short version.

1. **Open an issue first.** Describe the bug or idea so we can agree on the approach before you spend time on code.
2. **Keep pull requests small.** One change per PR is easier to review and faster to merge.
3. **Use conventional commits.** For example `fix: handle empty input` or `feat: add dark mode`. PR titles should follow the same style.
4. **Run the checks below** before you push.
5. **Be kind.** Everyone here follows the [Code of Conduct](CODE_OF_CONDUCT.md).

Found a security problem? Please do not open a public issue. See [SECURITY.md](SECURITY.md).

Editing website content rather than code? See the [Content Editing Guide](docs/content-editing-guide.md). For the architecture and accounts, see the [Developer Handoff Guide](docs/developer-handoff.md).

## Development

You need Node.js and pnpm 10 (versions are pinned in `mise.toml` and the `packageManager` field of `package.json`). Copy `.env.example` to `.env` and fill in the values you need.

```sh
pnpm install          # install dependencies (runs `nuxt prepare`)
pnpm dev              # dev server on http://localhost:3000
pnpm build            # production build
pnpm preview          # preview the production build locally
```

CI (`.github/workflows/ci.yml`) runs `pnpm install --frozen-lockfile` and `pnpm build` on every push and pull request, so make sure `pnpm build` passes before you open a PR. The build needs `LOOPS_API_KEY` to be set; for a local check any placeholder value works.

## Licence

This repository does not have a licence yet; one is still to be decided. Until it does, please ask in an issue before contributing anything substantial.
