# malavikamahesh.in

Static portfolio site for Malavika Mahesh. No build step: plain HTML, CSS and JS.

## Files
- `index.html`: the whole site (styles and scripts included)
- `assets/media/`: hero video loop and its poster frame
- `assets/logos/`: brand and client logos
- `CNAME`: tells GitHub Pages to serve the site on malavikamahesh.in
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Deploy on GitHub Pages
1. Create a public repository and upload everything in this folder to its root, including `CNAME` and `.nojekyll`.
2. Go to Settings → Pages. Under "Build and deployment", choose "Deploy from a branch", then `main` and `/ (root)`.
3. Point the domain at GitHub in GoDaddy DNS:
   - A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME for `www`: `<your-github-username>.github.io`
4. Once the certificate is issued (up to about an hour), tick "Enforce HTTPS" in Settings → Pages.

## Updating content
- Placeholder boxes are marked like `[Loop: Kaari launch content]`. Replace each with an `<img>` or a `<video autoplay muted loop playsinline>` pointing to a file in `assets/`.
- The accent colour is `--acc` at the top of the `<style>` block.
