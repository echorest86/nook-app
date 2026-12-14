# Nook website

**Live:** https://echorest86.github.io/nook-app/ (repository: github.com/echorest86/nook-app). To publish changes, edit files here and run `site/publish.sh "What changed"`.

A plain HTML and CSS site with no build step. It has four pages: `index.html` (landing), `privacy.html` (privacy policy), `support.html` (help and FAQ) and `404.html`.

## Already done
- Support email, privacy effective date (14 December 2026) and the absolute link-preview image address are filled in.

## After the app is live
- Point the badge link in index.html at the App Store URL and swap in Apple's official "Download on the App Store" badge from https://developer.apple.com/app-store/marketing/guidelines/

## Publish with GitHub Pages
1. Create a new public repository on GitHub, for example `nook-app`.
2. Upload the contents of this `site/` folder to the root of the repository, either through the web uploader or with git.
3. Go to the repository's Settings › Pages. Set Source to "Deploy from a branch", then pick `main` and the `/ (root)` folder, and save.
4. After a minute the site is live at `https://<your-github-username>.github.io/nook-app/`.
5. In App Store Connect, set:
   - **Support URL:** `https://<your-github-username>.github.io/nook-app/support.html`
   - **Privacy Policy URL:** `https://<your-github-username>.github.io/nook-app/privacy.html`
   - **Marketing URL (optional):** `https://<your-github-username>.github.io/nook-app/`
6. Optional: in the repository's Settings › General › Social preview, upload `../appstore/banners/github-social-1280x640.png`.

## Previewing locally
```bash
python3 -m http.server 8787 --directory site
```
Then open http://localhost:8787.
