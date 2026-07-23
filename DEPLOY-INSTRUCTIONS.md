# Deployment Instructions

## Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `project-codey-synthesis`
3. Description: `Interactive documentation of Project Codey Experience Synthesis`
4. Visibility: **Public**
5. DO NOT initialize with README
6. Click "Create repository"

## Step 2: Push Your Code

From this directory, run:

```bash
# Make sure you're in the right directory
cd /Users/melanie.morales/.aisuite/notebook/2026-07-17/project-codey-synthesis

# Add your GitHub repository as remote (replace YOUR-USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR-USERNAME/project-codey-synthesis.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** tab
3. Click **Pages** in the left sidebar
4. Under "Source", select **main** branch
5. Select **/ (root)** folder
6. Click **Save**

GitHub will show you a URL like:
`https://YOUR-USERNAME.github.io/project-codey-synthesis/`

**Wait 1-2 minutes** for the site to deploy.

## Step 4: Update README

Once your site is live, update the README.md with your actual URL:

```bash
# Edit README.md and replace the placeholder URL
# Then commit and push:
git add README.md
git commit -m "Update README with live site URL"
git push
```

## Your Live Site Will Be At:

`https://YOUR-USERNAME.github.io/project-codey-synthesis/`

---

## Quick Commands Reference

```bash
# View current directory
pwd

# Check git status
git status

# View remote URLs
git remote -v

# Open repository in browser (if using gh CLI)
gh repo view --web
```

## Troubleshooting

**Issue**: "Permission denied" when pushing
**Solution**: Make sure you're authenticated with GitHub. Run:
```bash
gh auth login
```

**Issue**: Pages not showing up
**Solution**: Wait 1-2 minutes, then check the Actions tab for deployment status

**Issue**: 404 error
**Solution**: Make sure the file is named `index.html` and Pages is set to deploy from main branch root folder
