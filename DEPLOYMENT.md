# How to Host Your Portfolio on GitHub

You have successfully prepared your local files. Now, follow these steps to put them online.

## Step 1: Create a Repository on GitHub
1. Go to [github.com](https://github.com) and log in.
2. Click the **+** icon in the top right corner and select **New repository**.
3. Name your repository (e.g., `my-portfolio`).
4. Make sure "Public" is selected.
5. **DO NOT** check "Add a README", ".gitignore", or "License" (we already have your files locally).
6. Click **Create repository**.

## Step 2: Push Your Code
Once created, GitHub will show you a page with commands. Look for the section **"…or push an existing repository from the command line"**.

Copy the commands that look like this (replace `YOUR-USERNAME` with your actual username):

```bash
git remote add origin https://github.com/YOUR-USERNAME/my-portfolio.git
git branch -M main
git push -u origin main
```

Paste these commands into your terminal/command prompt where your project is open.

## Step 3: Enable GitHub Pages
1. Go to your repository **Settings** tab.
2. On the left sidebar, click on **Pages**.
3. Under **Source**, select `Deploy from a branch`.
4. Under **Branch**, select `main` and ensure the folder is `/(root)`.
5. Click **Save**.

Wait a minute or two, and GitHub will provide you with a link (e.g., `https://your-username.github.io/my-portfolio/`). That is your live website URL!
