# My site

| To change | Edit |
|---|---|
| Name, email, links | `_config.yml` |
| Bio, personal line, research paragraph | `index.md` |
| Papers | `_data/publications.yml`, `_data/workshop_papers.yml` |
| Education, experience, honors, teaching | the matching file in `_data/` (an empty file hides that section) |
| Photo | add a square image as `assets/photo.jpg` |
| CV | add your CV as `assets/cv.pdf` (the link appears by itself) |
| Colors | top of `assets/site.css` |

## Publish

1. On GitHub, create a **public** repo named `USERNAME.github.io` (your username, in lowercase).
2. Put these files at the top level of the repo, on the `main` branch.
3. In the repo, go to Settings > Pages > Deploy from a branch > `main` and `/ (root)` > Save.
4. Open `https://USERNAME.github.io` after a few minutes (it can take up to 10). Every later push updates it.

If a push breaks the build, the Actions tab shows the error. It is usually a stray
colon or indent in a `.yml` file.

## Write a post

Add a file to `_posts/` named `2027-02-01-my-title.md`. Copy the top block from
`_drafts/example-post.md`. The Blog tab appears on its own with the first post.

## See who's visiting (only you can see this)

- **Which sites send people here, from which countries, and which pages they read:**
  sign up free at goatcounter.com, pick a code (say `ellen`), and put it in
  `goatcounter:` in `_config.yml`. It uses no cookies, so no banner is needed.
- **Which Google searches find you:** at search.google.com/search-console, add
  `https://USERNAME.github.io` as a URL-prefix property, choose the "HTML tag"
  method, then in `_config.yml` uncomment the `webmaster_verifications` lines
  and paste just the code from `content="..."`. Push, wait for the site to update, then press Verify.
  Search data starts showing after a few days.
