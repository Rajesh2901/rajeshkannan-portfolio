# Portfolio Deployment and Maintenance Guide

This guide helps you push your portfolio live on **GitHub Pages** (completely free and highly reliable) and details how to edit or update your portfolio in the future.

---

## Part 1: Initial Hosting on GitHub Pages (Free Hosting)

Since we have already initialized Git and made your first commit locally, follow these steps to connect it to your GitHub account:

### Step 1: Create a GitHub Repository
1. Log in to your account at [github.com](https://github.com).
2. Click the **New** repository button (or go to `github.com/new`).
3. Set the repository name (e.g., `portfolio` or `pm-portfolio`).
4. Set the visibility to **Public** (required for the free tier of GitHub Pages).
5. **CRITICAL:** Do NOT check any options to initialize with a README, `.gitignore`, or License (since your local files already have these).
6. Click **Create repository**.

### Step 2: Push Local Files to GitHub
Open your terminal or PowerShell in `C:\Users\rajes.RAJESHKANNAN\.gemini\antigravity\scratch\pm_job_search_automation\portfolio` and run the following three commands (replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub details):

```powershell
# 1. Link your local project to the GitHub remote repository
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# 2. Rename the active branch to 'main'
git branch -M main

# 3. Push your code to GitHub
git push -u origin main
```

*Note: If prompted, log in to your GitHub account in the pop-up window.*

### Step 3: Enable GitHub Pages
1. In your GitHub repository webpage, click on the **Settings** tab (the gear icon on the top menu).
2. On the left sidebar, click on **Pages** (under the "Code and automation" section).
3. Under **Build and deployment**:
   * **Source:** Select `Deploy from a branch`.
   * **Branch:** Select `main` (instead of `None`) and keep `/ (root)` selected.
4. Click the **Save** button.
5. Wait 1–2 minutes, then refresh the page. You will see a green banner at the top of the settings page:
   > 🌐 **Your site is live at** `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

---

## Part 2: How to Make Changes in the Future

### 1. Previewing Changes Locally
Before pushing updates live, test them on your machine:
1. Open your terminal in the portfolio directory.
2. Run the command: `python server.py`
3. Edit your files in your text editor (VS Code, etc.). 
4. Refresh your browser page at `http://localhost:8000` to see changes instantly.

### 2. Editing Text and Contact Details
All content is written in semantic HTML inside [index.html](file:///C:/Users/rajes.RAJESHKANNAN/.gemini/antigravity/scratch/pm_job_search_automation/portfolio/index.html).
* **To change your email or phone number:** Search for `rajeshkannan0129@gmail.com` in `index.html` and replace it.
* **To change your headlines:** Edit the text within the `<h1>` and `<p class="hero-subtitle">` tags in the Hero Section (lines 35–57).

### 3. Adding a New Project Card
To add a new project, locate the project section in `index.html` (search for `class="projects-grid"`) and copy-paste this template block:

```html
<div class="project-card glass-card" data-category="pm">
    <div class="project-header">
        <span class="impact-badge">OUTCOME METRIC (e.g. +20% Growth)</span>
        <h3>PROJECT TITLE</h3>
    </div>
    <div class="project-body">
        <p class="project-desc">
            Brief description of what the project does and the target audience.
        </p>
        <div class="project-meta">
            <strong>Your Role:</strong> Actions you owned, stakeholders you managed, or requirements you gathered.
        </div>
        <div class="chips">
            <span>Tech/Skill 1</span>
            <span>Tech/Skill 2</span>
            <span>Tech/Skill 3</span>
        </div>
    </div>
</div>
```
*   *Note: Set `data-category="pm"` for Product Management projects, or `data-category="eng"` for Technical Engineering projects.*

### 4. Changing your Profile Picture
* Place your new photo in the `portfolio/assets/` folder.
* Rename it to `avatar.png` (overwriting the previous avatar image).
* For best results, use a square image (e.g., 500x500 pixels).

---

## Part 3: Deploying Updates Live

Once you have saved your edits and verified them locally, publish them to your live website with these commands in your terminal:

```powershell
# 1. Stage all modified and new files
git add .

# 2. Commit the changes with a short message
git commit -m "Update: Added new projects and revised bio description"

# 3. Push to GitHub
git push origin main
```

Your live site at `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/` will update automatically within 60 seconds of the push.
