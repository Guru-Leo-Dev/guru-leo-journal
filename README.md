# Guru Leo Journal

A static personal blog. One HTML file, no build step, no dependencies.

## Files
- `index.html` : the whole site (styles, scripts and all posts live here)
- `manifest.json` : web app manifest
- `icon.svg`, `icon-*.png`, `favicon.ico` : tab and home-screen icons
- `.nojekyll` : keeps GitHub Pages from processing the files

## Run locally
    python3 -m http.server 8080
then open http://localhost:8080

## Deploy
Upload the contents of this folder to any static host. The site uses `#hash` links, so no redirect rules are needed.
- **Netlify**: drag the folder onto app.netlify.com/drop
- **Vercel**: `npx vercel --prod` inside the folder
- **Cloudflare Pages**: create a project and upload the folder, no build command, output directory `/`
- **GitHub Pages**: push the files to a repo, then Settings > Pages > deploy from branch

## Edit posts
Open `index.html` and find `var POSTS = [`. Newest post first. Each post has `slug`, `title`, `tags`, `date`, `min`, `dek` and a `body` made of blocks:
`['p','text']`, `['h','heading']`, `['ul',['item','item']]`, `['quote','text']`, `['code','language','source']`.
Entry numbers are generated from the order. Topic filter chips come from `var TOPICS`; a post shows under a chip when its `tags` include that name.

## Fonts
Inter Tight and Permanent Marker load from Google Fonts. Offline, the site falls back to Helvetica/Arial and a marker-style system font.
