# Repository Guidelines

## Project Structure & Module Organization
- `src/` contains the DI container core, decorators, providers, factories, and shared types. Tests that exercise runtime behavior live in `src/__tests__/`.
- `test/` contains Jest configuration and setup (`test/jest.config.js`, `test/jest.setup.ts`).
- `typescript/` holds shared and variant `tsconfig` files for CJS, ESM5, ESM2015, and types builds.
- `dist/` is the compiled output for published bundles.

## Build, Test, and Development Commands
- `yarn build`: clean and compile CJS, ESM5, ESM2015, and typings into `dist/`.
- `yarn clean`: remove `dist/` before a fresh build.
- `yarn test`: run Biome lint and Jest with the repo config.
- `yarn test:coverage`: run Jest with coverage output.
- `yarn test:inspect`: debug Jest tests with Node inspector.
- `yarn lint` / `yarn lint:fix`: check or auto-fix Biome lint issues in `src/` and `test/`.
- `yarn format`: apply Biome formatting across the repo.

## Coding Style & Naming Conventions
- Indentation is 2 spaces with no trailing commas and tight brackets (see `biome.json`).
- Biome handles formatting and linting; run `yarn lint` before submitting changes.
- File names in `src/` are kebab-case (e.g., `dependency-container.ts`); classes use PascalCase and functions/variables use camelCase.

## Testing Guidelines
- Tests run on Jest with `ts-jest`. Place unit tests under `src/__tests__/` and name them `*.test.ts` or `*.spec.ts`.
- Coverage collection targets `src/**/*.ts` and excludes type-only and index files.

## Commit & Pull Request Guidelines
- Recent commits use short, sentence-case summaries and often include a PR number in parentheses (e.g., `Release 4.10.0 (#267)`). Follow that pattern when possible.
- Release commits must be named `Release X.Y.Z` and include the version bump in `package.json`.
- PRs should include a clear description, test evidence, and any linked issues. A CLA is required for contributions.

## Sapling (Optional)
- This repo works with Git or Sapling. If you use Sapling, create and manage changes with `sl` and push to the GitHub remote as usual.
- Common flows: `sl status`, `sl diff`, `sl commit`, `sl pull`, `sl push`.

## Security & Reporting
- Do not file security issues in public trackers. Follow the reporting guidance in `SECURITY.md` (MSRC contact).
