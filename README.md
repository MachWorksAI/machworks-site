# Machworks Aerospace — GitHub Hosting Guide

This bundle contains everything you need to publish your site with images.

## What's inside

- `index.html` — your cleaned HTML (~630 KB, no embedded images)
- `images/` — 13 image files extracted from the original

## Setup steps (one-time, ~10 minutes)

### 1. Create a public repository on GitHub
- Click the "+" icon (top right) → "New repository"
- Name it something simple, e.g. `machworks-site` or `machworks-images`
- Make it **Public** (required for free image hosting via raw URLs)
- Click "Create repository"

### 2. Upload the files
On the new repo page:
- Click "uploading an existing file" (it's a link in the welcome text)
- Drag the entire `images/` folder into the upload area
- Also drag `index.html` if you want to keep everything together
- Scroll down, click "Commit changes"

### 3. Update the HTML to point to your images

Open `index.html` in any text editor and find-and-replace:

  FIND:    https://raw.githubusercontent.com/USERNAME/REPO/main/images/
  REPLACE: https://raw.githubusercontent.com/<your-username>/<your-repo>/main/images/

For example, if your username is `priya123` and your repo is `machworks-site`:

  REPLACE WITH: https://raw.githubusercontent.com/priya123/machworks-site/main/images/

That's it — every image URL will now point to your hosted files.

### 4. (Optional) Verify by opening one URL

Paste one of the URLs into a browser. You should see the image. If you see a 404,
double-check:
- The repository is public (Settings → General → "Danger zone" shows "Make private", meaning it's currently public)
- The branch is named `main` (not `master` — newer repos use main)
- The path matches exactly, including capitalization

## Tip: GitHub Pages (cleaner URLs, optional)

If you want even cleaner URLs and to host the whole site:
- Go to repo Settings → Pages
- Under "Source", select "Deploy from a branch", branch = `main`, folder = `/ (root)`
- Save. After ~1 minute your site is live at:
  https://<username>.github.io/<repo>/
