git --version
gh --version
gh auth login
#!/usr/bin/env bash
set -e

# === CONFIGURATION ===
REPO_NAME="cartrek-india"
PRIVATE=true # change to false if you want public

# === CHECK GH AUTH ===
if ! gh auth status &>/dev/null; then
  echo "❌ Please run 'gh auth login' first."
  exit 1
fi

# === INITIALIZE GIT (if not already) ===
if [ ! -d ".git" ]; then
  echo "⚙️ Initializing local Git..."
  git init
  git add .
  git commit -m "Initial commit: CarTrek India project"
  git branch -M main
fi

# === CREATE REPO ON GITHUB ===
echo "📦 Creating GitHub repo: $REPO_NAME ..."
gh repo create "$REPO_NAME" ${PRIVATE:+--private} --source=. --remote=origin --push

# === PUSH TO GITHUB ===
echo "🚀 Pushing local code to GitHub..."
git push -u origin main

# === SHOW FINAL REPO URL ===
USERNAME=$(gh api user --jq '.login')
echo "✅ Done! Repo created and pushed successfully."
echo "🔗 Repo URL: https://github.com/$USERNAME/$REPO_NAME"
chmod +x create_repo.sh
./create_repo.sh
✅ Done! Repo created and pushed successfully.
🔗 Repo URL: https://github.com/yourusername/cartrek-india
