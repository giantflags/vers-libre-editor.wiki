# Troubleshooting Guide

Common issues and their solutions for the Vers Libre Editor project.

## 🚀 Deployment Issues

### ❌ Changes Not Showing on Live Site

**Problem:** You pushed code but the live site hasn't updated.

**Solutions:**
1. **Wait longer** - GitHub Pages can take up to 10 minutes
2. **Hard refresh**: `Ctrl+Shift+R` (Windows) or `Cmd+Shift+R` (Mac)
3. **Check commit status** - look for green checkmark on GitHub
4. **Clear browser cache**

```bash
# Force a new deployment
git commit --allow-empty -m "Force rebuild"
git push origin main
```

### ❌ GitHub Pages Not Working

**Problem:** Repository doesn't have Pages option in Settings.

**Solutions:**
1. Ensure repository is **public** (or you have GitHub Pro)
2. Check **Settings > Pages**
3. Set source to "Deploy from a branch: main"
4. Ensure `index.html` exists in root directory

### ❌ 404 Error on Live Site

**Problem:** Live site shows "404 Not Found"

**Solutions:**
1. Check file is named `index.html` (not `Index.html`)
2. Ensure it's in the root directory, not a subfolder
3. Wait 5-10 minutes after pushing
4. Check GitHub Pages settings

## 💻 Development Issues

### ❌ Code Not Working Locally

**Problem:** Editor doesn't work when opening HTML file.

**Solutions:**
1. **Use Live Server**: Install VS Code "Live Server" extension
2. **Check console**: Press F12 → Console tab for errors
3. **File paths**: Ensure all paths are relative (`./logo.png` not `/logo.png`)
4. **JavaScript errors**: Check for syntax errors

### ❌ Images Not Loading

**Problem:** Logo or uploaded images don't display.

**Solutions:**
1. **Check file path**: `./vers-libre-logo.png` (starts with `./`)
2. **File exists**: Ensure logo file is in the same folder
3. **Case sensitive**: Check exact filename spelling
4. **File format**: Ensure it's a valid image format

```javascript
// Debug image loading
this.logoImage.onerror = () => {
    console.error('Logo failed to load:', this.logoImage.src);
};
```

### ❌ HEIC Files Not Working

**Problem:** HEIC files from iPhone won't upload.

**Solutions:**
1. **Add script**: Ensure heic2any library is loaded
```html
<script src="https://cdn.jsdelivr.net/npm/heic2any@0.0.4/dist/heic2any.min.js"></script>
```
2. **Check console**: Look for conversion errors
3. **Fallback**: Convert to JPG manually as backup

## 📱 Mobile Issues

### ❌ Canvas Looks Wrong on Mobile

**Problem:** Aspect ratio or sizing issues on phones.

**Solutions:**
1. **Viewport meta tag**:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
2. **CSS responsive**: Ensure canvas has `max-width: 100%`
3. **Test thoroughly**: Use browser dev tools mobile simulation

### ❌ Download Not Working on iOS

**Problem:** Download button doesn't work on iPhone/iPad.

**Solutions:**
1. **Special iOS handling**: Code detects iOS and opens new window
2. **Manual save**: Instruct users to "long press and save image"
3. **Alternative**: Share via iOS share sheet

## 🔧 Git Issues

### ❌ Permission Denied on Push

**Problem:** `git push` fails with permission error.

**Solutions:**
1. **Check credentials**: Ensure you're logged into correct GitHub account
2. **Use token**: GitHub requires personal access tokens now
3. **HTTPS vs SSH**: Try switching connection method

```bash
# Check current remote
git remote -v

# Change to HTTPS
git remote set-url origin https://github.com/username/repo.git
```

### ❌ Merge Conflicts

**Problem:** Git shows conflicts when pulling/merging.

**Solutions:**
1. **View conflicts**: Open conflicted files in VS Code
2. **Choose version**: Select which code to keep
3. **Mark resolved**: `git add filename` after fixing
4. **Complete merge**: `git commit`

### ❌ Accidentally Committed Wrong Files

**Problem:** Committed files you didn't mean to.

**Solutions:**
```bash
# Undo last commit, keep changes
git reset HEAD~1

# Remove file from staging
git reset HEAD filename

# Undo specific file
git checkout -- filename
```

## 🌐 Browser Issues

### ❌ Features Not Working in Safari

**Problem:** Some JavaScript features fail in Safari.

**Solutions:**
1. **Check compatibility**: Some newer JS features need polyfills
2. **Console errors**: Check Safari Web Inspector
3. **Test alternatives**: Provide fallbacks for Safari

### ❌ CORS Errors

**Problem:** Cross-origin errors when loading local files.

**Solutions:**
1. **Use Live Server**: Don't open HTML files directly
2. **Host locally**: Use simple HTTP server
3. **Check file paths**: Ensure relative paths

## 🎨 Canvas Issues

### ❌ Text Not Rendering

**Problem:** Text doesn't appear on canvas.

**Solutions:**
1. **Font loading**: Check if custom font loaded
```javascript
document.fonts.ready.then(() => {
    this.updatePreview();
});
```
2. **Canvas context**: Ensure 2D context is active
3. **Text color**: Check if text color matches background

### ❌ Image Quality Poor

**Problem:** Generated image looks blurry or pixelated.

**Solutions:**
1. **Canvas size**: Ensure high resolution (1080x1350)
2. **Image quality**: Use PNG format for better quality
3. **Scaling**: Avoid scaling up small images

## 📊 Performance Issues

### ❌ Slow Loading/Rendering

**Problem:** App is slow or unresponsive.

**Solutions:**
1. **Optimize images**: Compress large images before upload
2. **Reduce redraws**: Only update canvas when necessary
3. **Browser devtools**: Profile performance issues

## 🆘 Emergency Fixes

### 🚨 Site Completely Broken

```bash
# Reset to last working version
git log --oneline  # Find last good commit
git reset --hard COMMIT_HASH
git push origin main --force
```

### 🚨 Lost Work

```bash
# Check if work is stashed
git stash list
git stash pop

# Find lost commits
git reflog
git checkout COMMIT_HASH
```

### 🚨 Can't Push to GitHub

```bash
# Force push (CAREFUL!)
git push origin main --force

# Or create new branch
git checkout -b backup-branch
git push origin backup-branch
```

## 📞 Getting Help

1. **Check console**: F12 → Console tab
2. **GitHub Issues**: Create issue in repository
3. **Stack Overflow**: Search for specific error messages
4. **Git documentation**: [[git-scm.com](https://git-scm.com/doc)](https://git-scm.com/doc)

---

**Next:** [[Project Structure](https://claude.ai/chat/Project-Structure)](./Project-Structure) | **Previous:** [[Git Commands](https://claude.ai/chat/Git-Commands)](./Git-Commands)