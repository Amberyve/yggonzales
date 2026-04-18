# 🎓 Academic Portfolio Website — Deployment Guide

## File Structure
```
site/
├── index.html              ← Main webpage
├── assets/
│   ├── css/
│   │   └── style.css       ← All styles
│   ├── js/
│   │   └── main.js         ← Interactions & form handling
│   └── images/
│       └── (add photo.jpg here)
└── README.md
```

---

## 🚀 Deploy to GitHub Pages (Free)

### Step 1 — Create a GitHub Account
Go to https://github.com and sign up (free).

### Step 2 — Create a New Repository
1. Click the **+** icon → **New repository**
2. Name it: `yourusername.github.io`
   *(Replace `yourusername` with your actual GitHub username — this gives you a clean URL)*
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload Your Files
**Option A — Via browser (easiest):**
1. Open your new repository
2. Click **uploading an existing file**
3. Drag and drop ALL files and folders from this `site/` folder
4. Click **Commit changes**

**Option B — Via Git (for developers):**
```bash
cd site/
git init
git add .
git commit -m "Initial deploy"
git branch -M main
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```

### Step 4 — Enable GitHub Pages
1. Go to your repository → **Settings** → **Pages**
2. Under **Source**, select `main` branch, folder `/root`
3. Click **Save**

### Step 5 — Your site is live! 🎉
Visit: `https://yourusername.github.io`
*(It may take 1–2 minutes to go live)*

---

## ✏️ Personalizing Your Site

### Replace placeholder text
Open `index.html` in any text editor and find/replace all `[bracketed]` items:
- `[Your Field]` → your actual field (e.g., Computer Science)
- `[University Name]` → your university
- `Dr. Jane A. Scholar` → your name
- `scholar@university.edu` → your email
- Update stats (24 publications, 5 books, 18 years) to your real numbers

### Add your photo
1. Save your photo as `assets/images/photo.jpg`
2. In `index.html`, find the comment `<!-- To add your photo... -->`
3. Uncomment: `<img src="assets/images/photo.jpg" alt="Your Name">`
4. Delete the `<div class="portrait-placeholder">...</div>` block above it

### Add lecture PDFs
1. Create a folder: `assets/lectures/`
2. Upload your PDFs there (e.g., `assets/lectures/cs101.pdf`)
3. Update the `href="#"` links in the Lecture Notes section

### Enable the contact form
1. Sign up free at https://formspree.io
2. Create a new form — you'll get a Form ID like `xabcdefg`
3. In `index.html`, find `YOUR_FORM_ID` and replace it with your ID

### Use a custom domain (optional)
If you own a domain (e.g., `janescholar.com`):
1. Go to repo Settings → Pages → Custom domain
2. Enter your domain and save
3. Update DNS at your registrar to point to GitHub Pages

---

## 🔄 Updating Your Site
After any edits, re-upload changed files to GitHub (or `git push`) and changes go live within minutes.
