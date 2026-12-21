# Mohammed Ismail, portfolio

Plain HTML and CSS. No build step. Ready for GitHub Pages.

## What to upload

Upload only these to the repository root:

- `index.html`, `community.html`, `speaking.html`, `404.html`
- `style.css`
- `.nojekyll` (an empty file that tells GitHub to serve the files as they are)
- the `images/` folder
- this `README.md` (optional)

Do **not** upload `source-photos/` (full-size originals, up to 10 MB each) or `.claude/`.
`portfolio-site.zip` already contains exactly the files to upload.

## Put it on GitHub Pages

1. Create a repository. For a main site at `https://<username>.github.io`, name it `<username>.github.io`.
2. Upload the files above, so `index.html` is at the top level. On github.com: Add file > Upload files, then drag in the unzipped contents of `portfolio-site.zip`. Files starting with a dot can be hidden in Finder: press Cmd+Shift+. to show `.nojekyll`.
3. Open Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", pick `main` and `/ (root)`, then save.
4. Wait a minute or two. Your site appears at the address shown on that page.

## Edit

- `style.css`: colors and fonts are at the top. Change `--accent` to recolor the site.
- Video clips: `start=` and `end=` in each YouTube link are in seconds (minutes x 60 + seconds). Comments above each video give the times.
- Photos: resize to about 1600px on the long side before adding (in Preview: Tools > Adjust Size). Each page has a comment at the top showing how to add one.
- GitHub Pages is case-sensitive: `Photo.JPG` and `photo.jpg` are different files. Keep file names lowercase with no spaces.

## Test on your computer

Do not double-click the HTML files. YouTube refuses to play an embed from a `file://` address.
Run this in the folder instead, then open http://localhost:8000

    python3 -m http.server 8000
