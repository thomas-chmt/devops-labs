# DevOps labs

All my DevOps labs in one repository, one folder per lab.

| Folder | Content | Original repository |
|---|---|---|
| [lab-1](lab-1) | Flask app with unit and integration tests, linted with ruff in GitHub Actions | `Lab-devops` |
| [lab-2](lab-2) | Flask app with a Dockerfile, a Jenkinsfile and a GitHub Actions workflow | `lab-devops-2` |
| [lab-3](lab-3) | Node backend and React frontend, with a CI/CD pipeline that pushes images to Docker Hub | `devops-lab3` |
| [lab-4](lab-4) | React app (Create React App) | `lab-4-devops` |

Each lab keeps its full commit history. Work that was never merged is in the `lab-N/...` branches.

GitHub Actions only runs workflows from the root of a repository, so the ones in the
`lab-N/.github/workflows` folders are kept for reference and do not run here.
