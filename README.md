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

Day to day:

```bash
git switch role/hmi            # pick a role, then save resume.tex once to rebuild the PDF
# ...edit resume.tex, check resume.pdf...
git commit -am "HMI: tailor for <company>"
git push                       # every branch tracks origin
```

- **General change** (new job, new project, contact info): commit on `main`, then merge into each role branch and push:
  `git switch role/fullstack && git merge main && git push`
- **Role-specific tailoring**: commit on that role branch only.
- **New role**: `git switch -c role/<name> main`, then `git push -u origin role/<name>`
- **Sent a resume?** Tag it so the exact version can be rebuilt later:
  `git tag sent/2026-12-<company> && git push --tags`
- **Build**: `latexmk -pdf resume.tex` (PDFs and build files are gitignored).

Old snapshots live in `archive/*` tags (`git tag -l 'archive/*'`).
