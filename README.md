# Portfolio — Starter

This repository contains a minimal, responsive portfolio template you can customize.

Files:

- `index.html` — main page (edit your name, bio, and email here).
- `styles.css` — styles for layout and responsive behavior.
- `script.js` — small helpers (year, mobile nav toggle, smooth scroll).

Quick preview (PowerShell):

```powershell
python -m http.server 5500; Start-Process "http://localhost:5500"
```

Customize:

- Replace `Your Name` in `index.html` with your name.
- Update the `mailto:` address in the contact form to your email (`simbiroa@gmail.com`).
- Add project thumbnails and links in the Projects section.

Images:

- Create an `images/` folder in the project root and add the following files (placeholders are referenced in the HTML):
	- `images/profile.jpg` — your profile photo (recommended 800×800, will be cropped to fit).
	- `images/project1.jpg` — screenshot for Project 1 (recommended 1200×700).
	- `images/project2.jpg` — screenshot for Project 2 (recommended 1200×700).
	- `images/project3.jpg` — screenshot for Project 3 (recommended 1200×700).

	Provided placeholders (already added):

	- `images/project1.svg` — placeholder for Project 1 (used by default).
	- `images/project2.svg` — placeholder for Project 2 (used by default).
	- `images/project3.svg` — placeholder for Project 3 (used by default).

	If you prefer JPEG/PNG files, replace the `.svg` files or update `index.html` to point to `project1.jpg` / `project2.jpg` / `project3.jpg` after adding them.

Replace these files with your own images; the site will automatically use them.
 
Added placeholder:

- `images/developer.svg` — built-in developer illustration (already added). You can keep this, or replace `images/developer.svg` with your own `profile.jpg` and update `index.html` to point to `profile.jpg` instead.

Deploy to GitHub Pages:

1. Initialize a git repo (if needed): `git init`.
2. Commit and push to GitHub: `git add .` `git commit -m "Initial portfolio"` `git branch -M main` `git remote add origin <your-repo-url>` `git push -u origin main`.
3. In your GitHub repo settings -> Pages, set branch `main` and folder `/ (root)`.

If you want, I can:

- Customize visual style (colors, fonts, dark mode).
- Add more interactive sections (blog, case studies, lightbox demos).
- Convert to a React/Vite template or set up a deploy pipeline.

Tell me how you want it to look and I will continue.
