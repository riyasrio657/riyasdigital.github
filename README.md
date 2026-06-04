# Riyas Digital — SEO Content Website

Your complete SEO-ready website. Follow these steps to go live on GitHub Pages for FREE.

---

## Files in This Project

```
riyasdigital/
├── index.html          ← Homepage
├── blog.html           ← Blog listing page
├── about.html          ← About page
├── contact.html        ← Contact page
├── robots.txt          ← Tells Google what to crawl
├── sitemap.xml         ← Map of all your pages for Google
├── css/
│   └── style.css       ← All styling
├── js/
│   └── main.js         ← Basic interactions
└── blog/
    └── what-is-seo.html ← Your first article (template for all future articles)
```

---

## Step 1 — Create GitHub Account
Go to github.com → Sign Up (free) → Verify email

## Step 2 — Create a New Repository
- Click the "+" icon → New repository
- Repository name: **riyasdigital** (or your preferred name)
- Set to **Public**
- Do NOT check "Add README"
- Click "Create repository"

## Step 3 — Upload Your Files
- Click "uploading an existing file" link on the repository page
- Drag and drop ALL files and folders from this project
- Important: Upload the folder structure as-is (css/, js/, blog/ folders)
- Click "Commit changes"

## Step 4 — Enable GitHub Pages
- Go to your repository → Settings
- Click "Pages" in the left sidebar
- Under "Source" → Select "Deploy from a branch"
- Branch: **main** → Folder: **/ (root)**
- Click Save
- Wait 2–3 minutes

## Step 5 — Your Site is Live!
Your URL will be: **https://yourusername.github.io/riyasdigital/**

---

## Step 6 — Update Your URLs
Replace all instances of `https://riyasdigital.github.io/` with your actual URL.
Find and replace in: index.html, blog.html, about.html, contact.html, sitemap.xml, robots.txt

---

## Step 7 — Connect Google Analytics 4
1. Go to analytics.google.com → Create Account → Create Property
2. Get your Measurement ID (starts with G-)
3. Replace all `G-XXXXXXXXXX` in every HTML file with your real ID
4. Re-upload the changed files to GitHub

## Step 8 — Connect Google Search Console
1. Go to search.google.com/search-console
2. Add Property → URL prefix → Enter your GitHub Pages URL
3. Choose HTML tag verification method
4. Copy the meta tag → paste inside <head> of your index.html
5. Re-upload index.html → Click Verify
6. Go to Sitemaps → Enter: sitemap.xml → Submit

---

## Adding New Blog Articles

1. Copy `blog/what-is-seo.html`
2. Rename it (e.g. `blog/free-seo-tools.html`)
3. Edit: title, meta description, canonical URL, article content
4. Add the new URL to `sitemap.xml`
5. Upload both files to GitHub
6. Done — Google will find and index it

---

## SEO Reminders (Do This For Every Article)

- [ ] Title tag contains target keyword (under 60 chars)
- [ ] Meta description written (under 155 chars)
- [ ] H1 contains keyword
- [ ] At least 2 internal links to other articles
- [ ] Images have alt text
- [ ] URL is short and keyword-based
- [ ] Added to sitemap.xml
- [ ] Shared on LinkedIn after publishing

---

Built by Claude for Riyas — Chennai, India 🇮🇳
