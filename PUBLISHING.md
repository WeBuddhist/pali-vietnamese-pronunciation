# Releasing

This repository is published at <https://github.com/WeBuddhist/pali-vietnamese-pronunciation>. It is the source for the Vietnamese rules. The script-conversion package [WeBuddhist/pali_scripts_convertor](https://github.com/WeBuddhist/pali_scripts_convertor) carries a built copy of the engine.

## Before a release

```bash
npm test
npm run build:demo
```

Use Node 20 or newer. The recorded validation ran on Node 22.23.5. No dependency installation is needed.

1. Change the rules in `src/` and describe them in `MAPPING.md`, with a source in `docs/SOURCES.md`.
2. Add or update cases in `tests/fixtures/reference-cases.json`.
3. Bump the engine version in `src/index.js`, the profile versions in `src/profiles.js`, and `package.json`.
4. Record the change in `CHANGELOG.md` and re-measure `docs/VALIDATION.md` if readings changed.
5. Commit and push to `main`. The workflow in `.github/workflows/test.yml` runs the tests.

## Updating the script package

With both repositories cloned side by side:

```bash
cd pali_scripts_convertor
npm run build:vietnamese        # needs esbuild; rebuilds vietnamese/engine.js
cp ../pali-vietnamese-pronunciation/MAPPING.md docs/vietnamese/MAPPING.md
cp ../pali-vietnamese-pronunciation/docs/SOURCES.md docs/vietnamese/SOURCES.md
cp ../pali-vietnamese-pronunciation/tests/fixtures/reference-cases.json test/vietnamese-reference-cases.json
npm test
```

In the copied `MAPPING.md`, change the link `docs/SOURCES.md` to `SOURCES.md`. Update the engine version expected in `test/vietnamese.test.js`, bump the package version, and publish to npm.
