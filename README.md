# Optique Chouhada Website

This project is a multilingual static website for Optique Chouhada.

It contains separate HTML pages for each language and a shared media/assets folder used by the site.

## Project structure

- `index.html`
  - Main entry point for Netlify and browsers.
  - Redirects visitors to the default homepage language.
  - This file is required so the root URL works correctly on Netlify.

- `optique_chouhada_fr.html`
  - French version of the homepage.

- `optic_chouhada_en.html`
  - English version of the homepage.

- `optic_chouhada_ar.html`
  - Arabic version of the homepage.

- `optic_media/`
  - Contains images, icons, and other media/assets used by the website.

## Why `index.html` is needed

Netlify serves the root URL `/` by looking for an `index.html` file.

Without `index.html`, the site may show a **Page not found** error on the main Netlify URL, even if the other HTML pages exist and work correctly.

This project uses `index.html` as a simple redirect page to send visitors to the default homepage language.

## Default homepage language

Right now, `index.html` redirects to:

- `optique_chouhada_fr.html`

If you want a different default language, edit `index.html` and replace that filename with:

- `optic_chouhada_en.html` for English
- `optic_chouhada_ar.html` for Arabic

## Deployment on Netlify

This project is a static website, so deployment is simple.

### Recommended settings

- **Base directory:** leave empty
- **Build command:** leave empty
- **Publish directory:** leave empty

Because the HTML files are in the root of the repository, Netlify can publish the project directly without a build step.

## How to deploy

1. Upload the project files to a GitHub repository.
2. Connect the repository to Netlify.
3. Make sure `index.html` is in the root of the repo.
4. Trigger a deploy.

After deployment, your main site URL should work correctly.

## Language pages

The site includes three separate language entry pages:

- French: `optique_chouhada_fr.html`
- English: `optic_chouhada_en.html`
- Arabic: `optic_chouhada_ar.html`

You can open them directly in the browser if needed.

## Notes

- This is a static HTML/CSS/JS project.
- No special build tools are required.
- If assets are missing on deploy, verify that the `optic_media/` folder was uploaded correctly.
- If the homepage shows a 404 on Netlify, confirm that `index.html` exists in the repository root.

## Author / maintenance

Update this README whenever you rename files, add languages, or change the default homepage.
