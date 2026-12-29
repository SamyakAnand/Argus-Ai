# Contributing to ARGUS AI

Thanks for your interest in improving ARGUS. Contributions that improve source-grounded retrieval, data safety, evaluation, reliability, and documentation are welcome.

## Before opening a pull request

1. Read the [README](README.md), especially the current scope and product limitations.
2. For substantial changes, open an issue first to discuss the problem and proposed approach.
3. Keep pull requests focused and explain the user-visible impact.
4. Never commit API keys, credentials, local environment files, private datasets, or personal information.

## Development checks

Use Python 3.11+, Node.js 20+, and npm.

API tests (from the repository root):

```powershell
pytest -c apps/api/pytest.ini apps/api/tests
```

Web checks:

```powershell
cd apps/web
npm ci
npm run typecheck
npm run build
```

If a change adds behavior, add or update tests. In your pull request, state which commands you ran and their results.

## Engineering principles

- Preserve original user data; transformations should create derived outputs.
- Validate file types, payloads, schemas, and tool parameters at system boundaries.
- Keep retrieval and analysis evidence inspectable, with limitations stated clearly.
- Do not claim semantic correctness from citation-ID checks or fixture metrics.
- Keep credentials server-side and avoid logging sensitive data.
- Document experimental, optional, and not-yet-production-ready behavior accurately.

## Pull request checklist

- [ ] The change addresses one clear problem.
- [ ] Relevant tests and checks have been run.
- [ ] New behavior has tests or a reproducible manual verification procedure.
- [ ] Documentation and examples match the implementation.
- [ ] No secrets, private data, generated local files, or unrelated changes are included.
- [ ] Known limitations and migration implications are documented.

Please describe the problem, the change, verification performed, and any remaining limitations.
