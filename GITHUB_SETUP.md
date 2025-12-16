# GitHub Setup Instructions

Your code has been committed locally! Follow these steps to push to GitHub:

## Step 1: Create a GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **"+"** icon in the top right → **"New repository"**
3. Repository name: `hotel-lohra-inn-website` (or your preferred name)
4. Description: "Professional website for Hotel Lohra Inn"
5. Choose **Public** or **Private**
6. **DO NOT** initialize with README, .gitignore, or license (we already have these)
7. Click **"Create repository"**

## Step 2: Connect and Push to GitHub

After creating the repository, GitHub will show you commands. Use these:

### Option A: If you haven't created the repo yet
```bash
# Add the remote repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/hotel-lohra-inn-website.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

### Option B: If you already created the repo
```bash
# Just copy the commands GitHub shows you after creating the repo
# They will look like:
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
git branch -M main
git push -u origin main
```

## Step 3: Authentication

When you push, GitHub may ask for authentication:

**Option 1: Personal Access Token (Recommended)**
1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token (classic)
3. Select scopes: `repo` (full control)
4. Copy the token
5. Use the token as your password when prompted

**Option 2: GitHub Desktop**
- Download [GitHub Desktop](https://desktop.github.com/)
- Sign in and push through the GUI

## Quick Commands Reference

```bash
# Check status
git status

# See your commits
git log

# Add changes (if you make edits later)
git add .

# Commit changes
git commit -m "Your commit message"

# Push to GitHub
git push
```

## Troubleshooting

**If you get "remote origin already exists":**
```bash
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
```

**If you need to change the branch name:**
```bash
git branch -M main
```

**If push is rejected:**
```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```

---

**Your local repository is ready!** Just create the GitHub repo and push. 🚀

