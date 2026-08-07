# Ember landing page

A single-file static marketing page for Ember. No build step, no dependencies, no external requests, no analytics or tracking.

## Local preview

Open `index.html` in a browser, or serve the directory:

```sh
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Deploy

### Render (Static Site)

1. Push this repo to GitHub.
2. In the Render dashboard, choose **New → Static Site** and connect the repo.
3. Leave **Build Command** empty and set **Publish Directory** to `.` (the repo root).
4. Create the site. Render deploys on every push to the default branch.

### Netlify (drag and drop)

1. Go to https://app.netlify.com/drop
2. Drag the folder containing `index.html` onto the page.
3. Netlify publishes it immediately at a generated URL; rename the site in **Site settings** if you want.

No environment variables or build configuration are needed for either.
