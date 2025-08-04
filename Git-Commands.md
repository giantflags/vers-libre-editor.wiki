<p>Essential Git commands for managing your Vers Libre Editor project.</p>
<h2>🚀 Daily Workflow Commands</h2>
<h3>Check Status</h3>
<pre><code class="language-bash">git status
</code></pre>
<p>Shows which files are changed, staged, or untracked.</p>
<h3>Add Changes</h3>
<pre><code class="language-bash"># Add all changes
git add .

# Add specific file
git add filename.js

# Add multiple files
git add file1.html file2.css file3.js
</code></pre>
<h3>Commit Changes</h3>
<pre><code class="language-bash"># Commit with message
git commit -m "Your descriptive message here"

# Commit and add in one command
git commit -am "Message for already tracked files"
</code></pre>
<h3>Push to GitHub</h3>
<pre><code class="language-bash"># Push to main branch
git push origin main

# Push with upstream tracking (first time)
git push -u origin main
</code></pre>
<h2>📊 Checking History &amp; Status</h2>
<h3>View Commit History</h3>
<pre><code class="language-bash"># Simple one-line format
git log --oneline

# Detailed history
git log

# Last 5 commits
git log --oneline -5

# Graphical view
git log --oneline --graph
</code></pre>
<h3>Compare Changes</h3>
<pre><code class="language-bash"># See what changed since last commit
git diff

# See staged changes
git diff --cached

# Compare with specific commit
git diff HEAD~1
</code></pre>
<h2>🔄 Undoing Changes</h2>
<h3>Undo Uncommitted Changes</h3>
<pre><code class="language-bash"># Undo changes to specific file
git checkout -- filename.js

# Undo all uncommitted changes (CAREFUL!)
git checkout -- .
</code></pre>
<h3>Undo Last Commit (Keep Changes)</h3>
<pre><code class="language-bash">git reset HEAD~1
</code></pre>
<h3>Undo Last Commit (Lose Changes)</h3>
<pre><code class="language-bash">git reset --hard HEAD~1
</code></pre>
<h3>Fix Last Commit Message</h3>
<pre><code class="language-bash">git commit --amend -m "New message"
</code></pre>
<h2>🌿 Branch Management</h2>
<h3>Create New Branch</h3>
<pre><code class="language-bash"># Create and switch to new branch
git checkout -b feature-branch-name

# Or using newer syntax
git switch -c feature-branch-name
</code></pre>
<h3>Switch Branches</h3>
<pre><code class="language-bash"># Switch to existing branch
git checkout main
git switch main  # newer syntax
</code></pre>
<h3>Merge Branch</h3>
<pre><code class="language-bash"># Switch to main first
git checkout main

# Merge feature branch
git merge feature-branch-name
</code></pre>
<h3>Delete Branch</h3>
<pre><code class="language-bash"># Delete local branch
git branch -d feature-branch-name

# Force delete
git branch -D feature-branch-name
</code></pre>
<h2>🔄 Syncing with GitHub</h2>
<h3>Pull Latest Changes</h3>
<pre><code class="language-bash"># Pull from main branch
git pull origin main

# Pull and merge
git pull
</code></pre>
<h3>Fetch Without Merging</h3>
<pre><code class="language-bash">git fetch origin
</code></pre>
<h3>Clone Repository</h3>
<pre><code class="language-bash">git clone https://github.com/username/repository-name.git
</code></pre>
<h2>🚨 Emergency Commands</h2>
<h3>Stash Current Work</h3>
<pre><code class="language-bash"># Save current work temporarily
git stash

# Apply stashed work back
git stash pop

# List stashes
git stash list
</code></pre>
<h3>Force Push (Use Carefully!)</h3>
<pre><code class="language-bash">git push origin main --force
</code></pre>
<p><strong>⚠️ Warning:</strong> This overwrites remote history. Only use if you're sure!</p>
<h3>Reset to Remote State</h3>
<pre><code class="language-bash"># Reset local to match remote exactly
git fetch origin
git reset --hard origin/main
</code></pre>
<h2>🔧 Configuration Commands</h2>
<h3>Set User Info</h3>
<pre><code class="language-bash">git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
</code></pre>
<h3>Check Configuration</h3>
<pre><code class="language-bash"># See all config
git config --list

# See specific setting
git config user.name
</code></pre>
<h2>📋 Useful Aliases</h2>
<p>Add these to make commands shorter:</p>
<pre><code class="language-bash">git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.unstage 'reset HEAD --'
</code></pre>
<p>Now you can use: <code>git st</code> instead of <code>git status</code></p>
<h2>🎯 Common Workflows</h2>
<h3>Feature Development</h3>
<pre><code class="language-bash"># 1. Create feature branch
git checkout -b add-new-feature

# 2. Make changes and commit
git add .
git commit -m "Add new feature"

# 3. Switch back to main
git checkout main

# 4. Merge feature
git merge add-new-feature

# 5. Push to GitHub
git push origin main

# 6. Delete feature branch
git branch -d add-new-feature
</code></pre>
<h3>Quick Fix</h3>
<pre><code class="language-bash"># 1. Make changes
# 2. Commit and push in one go
git add . &amp;&amp; git commit -m "Quick fix for mobile issue" &amp;&amp; git push origin main
</code></pre>
<h3>Complete Development Workflow</h3>
<pre><code class="language-bash"># 1. Make your changes in VS Code
# 2. Add, commit, and push
git add .
git commit -m "Update feature X"
git push origin main
# 3. Update wiki with any new commands or issues you discover
</code></pre>
<p><strong>💡 Pro Tip:</strong> After every significant change, update the wiki with any new commands or solutions you discovered!</p>
<h2>❓ When to Use Each Command</h2>

Situation | Command
-- | --
See what changed | git status
Save progress | git add . && git commit -m "message"
Deploy changes | git push origin main
Undo last change | git checkout -- filename
See history | git log --oneline
Get latest code | git pull origin main
Start new feature | git checkout -b feature-name


<hr>
<p><strong>Next:</strong> <a href="https://claude.ai/chat/Development-Setup">Development Setup</a> | <strong>Previous:</strong> <a href="https://claude.ai/chat/Deployment-&amp;-Publishing">Deployment &amp; Publishing</a></p></body></html># Git Commands Reference

Essential Git commands for managing your Vers Libre Editor project.

## 🚀 Daily Workflow Commands

### Check Status
```bash
git status
```
Shows which files are changed, staged, or untracked.

### Add Changes
```bash
# Add all changes
git add .

# Add specific file
git add filename.js

# Add multiple files
git add file1.html file2.css file3.js
```

### Commit Changes
```bash
# Commit with message
git commit -m "Your descriptive message here"

# Commit and add in one command
git commit -am "Message for already tracked files"
```

### Push to GitHub
```bash
# Push to main branch
git push origin main

# Push with upstream tracking (first time)
git push -u origin main
```

## 📊 Checking History & Status

### View Commit History
```bash
# Simple one-line format
git log --oneline

# Detailed history
git log

# Last 5 commits
git log --oneline -5

# Graphical view
git log --oneline --graph
```

### Compare Changes
```bash
# See what changed since last commit
git diff

# See staged changes
git diff --cached

# Compare with specific commit
git diff HEAD~1
```

## 🔄 Undoing Changes

### Undo Uncommitted Changes
```bash
# Undo changes to specific file
git checkout -- filename.js

# Undo all uncommitted changes (CAREFUL!)
git checkout -- .
```

### Undo Last Commit (Keep Changes)
```bash
git reset HEAD~1
```

### Undo Last Commit (Lose Changes)
```bash
git reset --hard HEAD~1
```

### Fix Last Commit Message
```bash
git commit --amend -m "New message"
```

## 🌿 Branch Management

### Create New Branch
```bash
# Create and switch to new branch
git checkout -b feature-branch-name

# Or using newer syntax
git switch -c feature-branch-name
```

### Switch Branches
```bash
# Switch to existing branch
git checkout main
git switch main  # newer syntax
```

### Merge Branch
```bash
# Switch to main first
git checkout main

# Merge feature branch
git merge feature-branch-name
```

### Delete Branch
```bash
# Delete local branch
git branch -d feature-branch-name

# Force delete
git branch -D feature-branch-name
```

## 🔄 Syncing with GitHub

### Pull Latest Changes
```bash
# Pull from main branch
git pull origin main

# Pull and merge
git pull
```

### Fetch Without Merging
```bash
git fetch origin
```

### Clone Repository
```bash
git clone https://github.com/username/repository-name.git
```

## 🚨 Emergency Commands

### Stash Current Work
```bash
# Save current work temporarily
git stash

# Apply stashed work back
git stash pop

# List stashes
git stash list
```

### Force Push (Use Carefully!)
```bash
git push origin main --force
```
**⚠️ Warning:** This overwrites remote history. Only use if you're sure!

### Reset to Remote State
```bash
# Reset local to match remote exactly
git fetch origin
git reset --hard origin/main
```

## 🔧 Configuration Commands

### Set User Info
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Check Configuration
```bash
# See all config
git config --list

# See specific setting
git config user.name
```

## 📋 Useful Aliases

Add these to make commands shorter:

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.unstage 'reset HEAD --'
```

Now you can use: `git st` instead of `git status`

## 🎯 Common Workflows

### Feature Development
```bash
# 1. Create feature branch
git checkout -b add-new-feature

# 2. Make changes and commit
git add .
git commit -m "Add new feature"

# 3. Switch back to main
git checkout main

# 4. Merge feature
git merge add-new-feature

# 5. Push to GitHub
git push origin main

# 6. Delete feature branch
git branch -d add-new-feature
```

### Quick Fix
```bash
# 1. Make changes
# 2. Commit and push in one go
git add . && git commit -m "Quick fix for mobile issue" && git push origin main
```

### Complete Development Workflow
```bash
# 1. Make your changes in VS Code
# 2. Add, commit, and push
git add .
git commit -m "Update feature X"
git push origin main
# 3. Update wiki with any new commands or issues you discover
```

**💡 Pro Tip:** After every significant change, update the wiki with any new commands or solutions you discovered!

## ❓ When to Use Each Command

| Situation | Command |
|-----------|---------|
| See what changed | `git status` |
| Save progress | `git add . && git commit -m "message"` |
| Deploy changes | `git push origin main` |
| Undo last change | `git checkout -- filename` |
| See history | `git log --oneline` |
| Get latest code | `git pull origin main` |
| Start new feature | `git checkout -b feature-name` |

---

**Next:** [[Development Setup](https://claude.ai/chat/Development-Setup)](./Development-Setup) | **Previous:** [[Deployment & Publishing](https://claude.ai/chat/Deployment-&-Publishing)](./Deployment-&-Publishing)