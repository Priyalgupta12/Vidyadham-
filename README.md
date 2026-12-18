# Vidyadham

A welcoming, responsive landing page for **Vidyadham**—a place to learn with purpose, grow with confidence, and build a brighter future. Built with plain HTML, CSS, and JavaScript: no framework, build step, or package installation required.

## Run it locally

### Option 1: Open the page

Open `index.html` in a modern browser. Most of the site works directly from the file system.

### Option 2: Start a local web server

From the project directory, run either command:

```bash
# Python 3
python3 -m http.server 8000
```

```bash
# Node.js (no packages required)
npx serve .
```

Then visit [http://localhost:8000](http://localhost:8000) (or the address printed by `serve`). Stop the server with `Ctrl+C`.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Page content, semantic structure, and metadata |
| `styles.css` | Responsive layout, visual design, and reduced-motion support |
| `script.js` | Mobile navigation, current footer year, and email enquiry form |

## Make it yours

- **Update the identity and copy:** Edit the title, descriptions, navigation, and page text in `index.html`.
- **Tune the look:** Adjust the color variables near the top of `styles.css`; layout breakpoints and responsive rules are in the same file.
- **Set the enquiry email:** In `script.js`, replace `hello@vidyadham.example` with an inbox you control. The form opens the visitor's email application with the message filled in; it does not send or store submissions itself.
- **Use your own fonts:** The page currently loads DM Sans and Manrope from Google Fonts. Change the font link in `index.html` and the `--display` / `--body` variables in `styles.css` to use different fonts. System-font fallbacks are included.
- **Add real institute details:** Replace the adaptable brand copy with verified address, contact, admissions, and program information before publishing.

## Accessibility and browser support

The page uses semantic landmarks, a skip link, visible focus behavior, labelled form controls, descriptive image text, and an accessible live status message. It also honors the browser's reduced-motion preference. Use a current version of Chrome, Firefox, Safari, or Edge.

## Publish

The site is static and can be deployed to GitHub Pages or any static hosting provider. For GitHub Pages, push these files to the repository's `main` branch, then enable Pages for the branch in the repository's **Settings → Pages**.
