# beta-deploy-to-github-pages

A GitHub Actions template for deploying a **beta branch** alongside your main site on GitHub Pages.

```
https://<user>.github.io/<repo>/        ← main branch
https://<user>.github.io/<repo>/beta/   ← develop branch (beta)
```

## How It Works

| Workflow | Trigger | Deploys to |
|---|---|---|
| `deploy.yml` | push to `main` | `/` (root) |
| `deploy-beta.yml` | push to `develop` | `/beta/` |

When `develop` is pushed, the workflow:
1. Builds the beta version
2. Downloads the latest **main** build from GitHub Actions artifacts
3. Places the beta build at `dist/beta/`
4. Deploys the combined `dist/` to GitHub Pages

## Setup

### 1. Copy the workflow files

Copy `.github/workflows/deploy.yml` and `.github/workflows/deploy-beta.yml` into your repository.

### 2. Enable GitHub Pages via `gh` CLI

```bash
# Enable GitHub Pages with GitHub Actions as the source
gh api repos/:owner/:repo/pages \
  --method POST \
  -H "Accept: application/vnd.github+json" \
  -f build_type=workflow \
  -f source='{"branch":"main","path":"/"}'
```

Or using the GitHub web UI:  
**Settings → Pages → Source → GitHub Actions**

### 3. Customize the build step

Edit the **Build** step in both workflow files to match your project:

```yaml
# For Vite projects (default)
- name: Build
  run: npm run build
  env:
    VITE_BASE_PATH: /${{ github.event.repository.name }}/

# For Create React App
- name: Build
  run: npm run build
  env:
    PUBLIC_URL: /${{ github.event.repository.name }}/

# For Next.js (static export)
- name: Build
  run: npm run build && npm run export
```

Also update the output directory in the **Upload artifact** step if your build output is not `./dist`:

```yaml
- name: Upload artifact
  uses: actions/upload-pages-artifact@v3
  with:
    path: './dist'   # ← change to 'build', 'out', etc. as needed
```

### 4. Create the `develop` branch

```bash
git checkout -b develop
git push origin develop
```

### 5. Push and verify

- Push to `main` → check `https://<user>.github.io/<repo>/`
- Push to `develop` → check `https://<user>.github.io/<repo>/beta/`

> **Note:** The beta deploy requires at least one successful `main` deploy first (to have the `main-dist` artifact available).

## Checking Pages Status

```bash
# Check GitHub Pages status
gh api repos/:owner/:repo/pages

# List recent workflow runs
gh run list --repo <owner>/<repo>

# View a specific run's logs
gh run view <run-id> --log
```

## Troubleshooting

| Problem | Solution |
|---|---|
| Beta deploy fails with "artifact not found" | Run `main` deploy first so `main-dist` artifact exists |
| Pages not enabled | Run the `gh api` command in Step 2 |
| Wrong base path | Check `VITE_BASE_PATH` (or equivalent) matches your repo name |
