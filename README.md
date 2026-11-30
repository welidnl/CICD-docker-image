# CICD-docker-image

This is a workflow I built that demonstrates how you can use Continuous Integration and Continuous Deployment to lint code, then build and push an image to a container registry (in this case Docker Hub).

## What the Project Does:

Whenever code is pushed to the main branch an automated workflow runs to:

1. **Set up and check the code:** Installs Node on the runner, installs the project's dependencies and lints the app with ESLint.
2. **Build & Deploy:** Packages the Node application into a Docker container and uploads it to Docker Hub.

## Repository Structure:

```text
.
├── .github/
│   └── workflows/
│       └── docker.yml          # CI/CD workflow
├── app_node/
│   ├── Dockerfile              # Image definition
│   └── rock-game.js            # Rock, Paper, Scissors app
├── eslint.config.mjs           # ESLint configuration
├── package.json                # Project dependencies (ESLint)
├── package-lock.json           # Locked dependency versions
└── README.md
```

## Continuous Integration and Delivery (CI/CD)

The workflow lives at `.github/workflows/docker.yml` and runs as a single `build` job on an `ubuntu-latest` runner.

**Triggers**

- Every push to the `main` branch
- Manually, using `workflow_dispatch` from the Actions tab

**Steps:**

1. **Checkout code** (`actions/checkout@v7`) clones the repository onto the runner so the Dockerfile and app source are available.
2. **Set up Node.js** (`actions/setup-node@v4`) installs Node 20 on the runner.
3. **Install dependencies** (`npm ci`) installs the exact versions listed in `package-lock.json`, including ESLint and its config packages.
4. **Run ESLint** (`npx eslint app_node/`) lints the application code. If any rule fails, the job stops and the image is not built or pushed.
5. **Log in to Docker Hub** (`docker/login-action@v3`) authenticates using the `DOCKERHUB_USERNAME` and `DOCKERHUB_PAT` secrets, so no credentials are stored in the repository.
6. **Build and push** (`docker/build-push-action@v6`) builds the image using `app_node` as the build context and pushes it to Docker Hub with two tags: `latest` and the commit SHA (`${{ github.sha }}`). The SHA tag links each image to the exact commit it was built from, so every build is traceable and can be rolled back to, and it is never overwritten by later pushes.

**Linting (CI)**

Linting is handled by [ESLint](https://eslint.org/) and configured in `eslint.config.mjs` at the root of the repository.

- The config extends ESLint's `recommended` rule set, which catches common problems such as unused variables, undefined variables and unreachable code.
- Files are treated as CommonJS with Node globals, since the app is a Node script.
- The workflow lints only the `app_node/` folder.
- Because the lint step runs before the Docker steps, code that fails linting never gets built into an image or pushed to Docker Hub.

To run the linter locally:

```bash
npm install
npx eslint app_node/
```

**The Docker image**

The Dockerfile in `app_node/` uses `node:20-slim` as the base image, copies `rock-game.js` into `/rock-game`, and runs it with `node rock-game.js` when the container starts.

**Secrets:**

Add these under Settings → Secrets and variables → Actions:

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub account name |
| `DOCKERHUB_PAT` | Docker Hub personal access token (create one under Account Settings → Personal access tokens) |

## Running the Image

```bash
docker pull welidnl/workflow-repo:v1.0
docker run welidnl/workflow-repo:v1.0
```

### Screenshots

**Successful GitHub Actions run**

![GitHub Actions run](images/actions-run.png)

**Image published on Docker Hub**

![Docker Hub repository](images/dockerhub-repo1.png)


## Technologies used:

GitHub Actions, Docker, Docker Hub, Node.js, ESLint

