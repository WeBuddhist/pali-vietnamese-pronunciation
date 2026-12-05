# Publish this folder on GitHub

Suggested repository name: **pali-vietnamese-pronunciation**.

Suggested description:

> Roman Pāli to Vietnamese pronunciation aids, with study and chanting profiles, source alignment, an offline demo, and a batch CLI.

## Publish with Git

The intended home is <https://github.com/webuddhist/pali-vietnamese-pronunciation>. To publish this folder to an empty repository:

```bash
git init -b main
git add .
git commit -m "Pali Vietnamese pronunciation converter 0.2.0"
git remote add origin https://github.com/webuddhist/pali-vietnamese-pronunciation.git
git push -u origin main
```

Publish the contents of this folder as the repository root, so the main README and `package.json` are at the top level. Create the remote repository empty: this folder already has a README, a license and Git ignore rules. The workflow in `.github/workflows/test.yml` runs the tests on every push and pull request.

## Local use

Open `demo.html` in a browser, or use Node 20 or newer:

```bash
npm test
node bin/pali-vi.mjs --help
```

The recorded validation ran on Node 22.23.5. No dependency installation is needed for these commands.

## GitHub and npm publication

The `private: true` field in `package.json` prevents accidental publication to an npm registry. It does not control the visibility of a GitHub repository. You can publish this source repository publicly while retaining that field.

An npm release is a separate step: choose an available package name, configure its metadata, review the package contents, and deliberately change the private flag when you intend to publish to npm. This archive is prepared for GitHub source publication and local use.

## Project documentation

- `README.md`: API, CLI, profiles, and integration guidance.
- `MAPPING.md`: the complete pronunciation mapping specification.
- `docs/SOURCES.md`: researched projects and pronunciation sources.
- `docs/VALIDATION.md`: tests, comparison results, and remaining review work.
- `CONTRIBUTING.md`: how to propose code or pronunciation changes.
- `CHANGELOG.md`: release history.

Keep the documented review status visible when describing this initial release. It provides a working converter and sample validation; a complete converted canon and teacher certification are separate deliverables.
