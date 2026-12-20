# Resume

One LaTeX source (`resume.tex`), one branch per target role.

| Branch | Purpose |
|---|---|
| `main` | Base resume — shared facts (jobs, projects, header, education) |
| `role/fullstack` | Full-stack roles |
| `role/frontend-react` | Frontend / React.js roles |
| `role/react-native` | Mobile / React Native roles |
| `role/hmi` | HMI / robotics UI roles |

## Workflow

- **General change** (new job, new project, contact info): commit on `main`, then merge into each role branch:
  `git switch role/fullstack && git merge main`
- **Role-specific tailoring**: commit on that role branch only.
- **New role**: `git switch -c role/<name> main`
- **Sent a resume?** Tag it so the exact version can be rebuilt later:
  `git tag sent/2026-12-<company>`
- **Build**: `latexmk -pdf resume.tex` (PDFs and build files are gitignored).

Old snapshots live in `archive/*` tags (`git tag -l 'archive/*'`).
