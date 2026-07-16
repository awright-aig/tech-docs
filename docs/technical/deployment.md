# Deployment

How changes go from local edit to live website.

## The pipeline

```
[ You edit a file in /workspace/<project>/ ]
                    ↓
[ git add + commit + push to GitHub ]
                    ↓
[ Hostinger's auto-deploy polls GitHub every ~2 min ]
                    ↓
[ Hostinger pulls the latest commit to public_html/ ]
                    ↓
[ Live at https://domain.com/ ]
```

Total time: **~3-5 minutes** from commit to live.

## Initial setup (one-time per project)

### 1. Create the GitHub repo

```bash
gh repo create awright-aig/<project-name> --public
# or via the GitHub web UI
```

### 2. Push the initial code

```bash
cd /workspace/<project>
git init
git remote add origin https://github.com/awright-aig/<project-name>.git
git add .
git commit -m "Initial commit"
git push -u origin main
```

### 3. Connect Hostinger to GitHub

1. Log into hPanel → **Files → Git**
2. Click **Add Repository** or **Create Git Repository**
3. Choose **GitHub** as provider
4. Authorize Hostinger's GitHub app (or use a PAT)
5. Select the repo, branch (`main`), and deploy path (`public_html/`)
6. Click **Create** / **Deploy**

### 4. Verify

Visit `https://<domain>/` and check the live site.

## Daily deploy workflow

```bash
cd /workspace/<project>

# 1. Make your edit
vim index.html

# 2. Check what changed
git diff

# 3. Stage + commit
git add -p                     # review hunks
git commit -m "fix: correct typo in footer phone number"

# 4. Push
git push origin main

# 5. Wait ~2 min, then hard-refresh live site
#    (Cmd/Ctrl + Shift + R) to bypass browser cache
```

## Troubleshooting

### Auto-deploy isn't picking up changes

**Symptom:** Pushed commit is on GitHub, but live site shows the old version.

**Diagnose:**
```bash
# Check what's on the live server
curl -sI https://domain.com/ | grep -iE 'last-modified'
# Compare to the last commit time
git -C /workspace/<project> log -1 --format=%ci
```

**Fix:**
1. Wait 5 minutes (Hostinger's poller can lag)
2. Manually trigger from hPanel → Files → Git → "Pull" or "Deploy"
3. If still failing: hPanel → Files → Git → Disconnect → Reconnect

### Browser is showing the old version

**Symptom:** Live site is updated, but my browser shows the old content.

**Fix:** Hard refresh — `Cmd + Shift + R` (Mac) or `Ctrl + Shift + R` (Windows/Linux)

### Caching issues with CSS/JS

**Symptom:** HTML is updated but CSS/JS is stale.

**Fix:** Add a query string to bust cache: `?v=2` on the link tag.

```html
<link rel="stylesheet" href="assets/css/styles.css?v=2">
```

Or configure Hostinger to send `Cache-Control: no-cache` on those files (advanced).

## Rollback

If a deploy breaks something:

```bash
# Option 1: Revert the commit
git revert HEAD
git push

# Option 2: Reset to a previous commit
git reset --hard <previous-commit-sha>
git push --force   # ⚠️ force-push to main
```

## Environment variables / secrets

- Never commit secrets to the repo
- Use hPanel's environment variables for runtime secrets
- PATs and API keys go in `~/.bashrc` on the local machine
- For shared secrets across team: use a password manager (1Password, Bitwarden)

## Branch strategy

For solo work:
- `main` is always deployable
- No feature branches needed
- Commit directly to main, deploy is automatic

For team work:
- `feature/<name>` branches for new work
- PR review before merge to main
- Auto-deploy runs on main only
