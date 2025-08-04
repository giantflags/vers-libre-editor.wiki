# Deployment & Publishing

This page covers how to deploy your changes and publish updates to the live site.

## 🚀 Quick Deploy (Most Common)

```bash
# Save your changes in VS Code first, then:
git add .
git commit -m "Brief description of your changes"
git push origin main
```

**⏱️ Wait Time:** 1-3 minutes for GitHub Pages to update

## 📋 Step-by-Step Deployment

### 1. Check What Changed
```bash
git status
```
This shows which files you've modified.

### 2. Add Your Changes
```bash
# Add all changed files
git add .

# Or add specific files
git add filename.js filename.html
```

### 3. Commit with Message
```bash
git commit -m "Add HEIC support and fix mobile issues"
```

**💡 Good commit messages:**
- `"Fix mobile canvas aspect ratio"`
- `"Add 30pt font sizing"`
- `"Update gradient default to 30%"`

### 4. Push to GitHub
```bash
git push origin main
```

### 5. Verify Deployment
1. Go to your repository on GitHub
2. Check for green checkmark next to latest commit
3. Visit your live site: `https://yourusername.github.io/repositoryname`

## 🌐 Alternative Deployment: Netlify

If you want faster deployments or custom domains:

### Option 1: Netlify Drop
1. Go to [[netlify.com/drop](https://netlify.com/drop)](https://netlify.com/drop)
2. Drag your project folder
3. Get instant live URL

### Option 2: Connect GitHub to Netlify
1. Sign up at [[netlify.com](https://netlify.com/)](https://netlify.com)
2. Click "New site from Git"
3. Connect your GitHub repository
4. Auto-deploys on every push!

## ⚠️ Troubleshooting Deployment

### Changes Not Showing Up?
1. **Wait longer** - GitHub Pages can take up to 10 minutes
2. **Hard refresh** your browser: `Ctrl+Shift+R` (or `Cmd+Shift+R` on Mac)
3. **Check commit status** on GitHub - look for green checkmark

### Deploy Failed?
```bash
# Check for errors
git status
git log --oneline

# Force push if needed (use carefully!)
git push origin main --force
```

### Site Not Loading?
1. Check GitHub Pages settings: **Settings > Pages**
2. Ensure source is set to "Deploy from branch: main"
3. Check that `index.html` exists in root directory

## 📊 Checking Deployment Status

### Via GitHub Interface
1. Go to repository **"Actions"** tab
2. See deployment status and logs

### Via GitHub Pages Settings
1. **Settings > Pages**
2. See current deployment status
3. View custom domain settings

## 🔄 Rollback to Previous Version

If something breaks:

```bash
# See recent commits
git log --oneline

# Rollback to specific commit
git reset --hard COMMIT_HASH
git push origin main --force
```

**⚠️ Warning:** `--force` overwrites history. Use carefully!

## 📱 Testing Before Deploy

### Local Testing
1. Open `index.html` directly in browser
2. Use VS Code Live Server extension
3. Test on different screen sizes

### Mobile Testing
1. Use browser dev tools (F12)
2. Test with actual mobile devices
3. Check both portrait and landscape modes

---

**Next:** [[Git Commands](https://claude.ai/chat/Git-Commands)](./Git-Commands) | **Previous:** [[Home](https://claude.ai/chat/Home)](./Home)