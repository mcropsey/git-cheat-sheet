

# Git Cheat Sheet (One Page)

This cheat sheet covers the most common Git commands for
starting a new project, daily work, and fixing mistakes.

---

## 🚀 Brand-New Project → GitHub

```bash
git init
git config user.name "mcropsey"
git config user.email "mcropsey@gmail.com"
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main


⸻

🔁 Daily Workflow

git status
git add .
git commit -m "Describe the change"
git push


⸻

🔍 Check Repository State

git status
git log --oneline --graph --decorate
git branch
git remote -v


⸻

➕ Add / ➖ Remove Files

git add file.yml
git add .
git rm file.yml
git restore file.yml


⸻

🛠 Fix Common Mistakes (Safe)

Forgot to add a file

git add missing-file
git commit --amend

Change last commit message

git commit --amend -m "New commit message"

Unstage a file

git restore --staged file.yml


⸻

⏪ Undo Changes (Local Only)

git restore file.yml
git reset --soft HEAD~1
git reset --hard HEAD~1

⚠️ --hard permanently deletes changes.

⸻

🌿 Branching Basics

git checkout -b feature-branch
git checkout main
git merge feature-branch
git branch -d feature-branch


⸻

🔄 Sync with Remote

git pull
git pull --rebase


⸻

🧯 Remote Recovery

Merge unrelated histories

git pull origin main --allow-unrelated-histories

Reset local branch to remote

git fetch origin
git reset --hard origin/main


⸻

🚫 .gitignore Essentials

secrets.yml
__pycache__/
*.pyc
.DS_Store


⸻

🔐 Authentication Notes
	•	Username: GitHub username
	•	Password: GitHub Personal Access Token (PAT)
	•	Do NOT use GitHub account password

⸻

✅ Git Golden Rules
	•	Always run git status
	•	Commit small, logical changes
	•	Never commit secrets
	•	Push often

⸻


---

