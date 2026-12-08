# Avira Health Pavilion website

A static one-page site with no build step. Open `index.html` in a browser, or host the folder as it is (GitHub Pages, Netlify, Vercel or any web server).

## Files
- `index.html`: the whole page (HTML, CSS and JavaScript)
- `images/`: photos and illustrations
- `fonts/`: New Icon Serif (headlines) and Campaign (body text)
- `favicon.svg`, `favicon.png`, `apple-touch-icon.png`: tab and home-screen icons

## GitHub Pages
1. Upload these files to the root of a repository.
2. Go to Settings → Pages, set Source to "Deploy from a branch", then pick `main` and `/ (root)`.

## Contact form
Messages are sent through [Web3Forms](https://web3forms.com). The access key is set in the contact-form script near the end of `index.html` (`WEB3FORMS_KEY`). It is meant to be public, and messages go to the inbox the key was created for.

## Fonts
Check that the font licenses for New Icon Serif and Campaign cover use on a public website.
