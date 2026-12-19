# Vidyadham

A modern, responsive education website for **Vidyadham**. It introduces the learning approach, explains the community's values, and includes a simple contact form.

This project is made with only **HTML, CSS, and JavaScript**. You do not need to install a framework or build the project before viewing it.

## What the website includes

- A welcoming homepage with a brief introduction
- Sections about Vidyadham's learning approach and values
- A mobile-friendly navigation menu
- A responsive layout for phones, tablets, and computers
- A contact form that includes the visitor's topic in an email prepared by their email application
- Automatic update of the copyright year
- Keyboard-friendly navigation and support for reduced-motion preferences

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Contains the website text and page structure |
| `styles.css` | Controls colors, layout, fonts, and mobile responsiveness |
| `script.js` | Handles the mobile menu, footer year, and contact form |

## View the website locally

### Easy option: open the file

1. Download or clone this repository.
2. Open `index.html` in a web browser.

### Recommended option: use a local web server

A local server prevents browser issues with relative files and makes the website behave more like a published site.

With Python 3:

```bash
python3 -m http.server 8000
```

With Node.js:

```bash
npx serve .
```

Open [http://localhost:8000](http://localhost:8000) in a browser. Stop the server by pressing `Ctrl+C` in the terminal.

## Customize the website

### Change the text

Update the headings, descriptions, navigation labels, and contact text in `index.html`.

### Change the colors and design

Open `styles.css` and edit the color variables near the top of the file:

```css
:root {
  --paper: #f8f6f0;
  --ink: #202a27;
  --green: #23483e;
  --lime: #d7ed86;
  --orange: #e58b5d;
}
```

### Set the contact email

Open `script.js` and replace this placeholder address:

```js
mailto:hello@vidyadham.example
```

The contact form opens the visitor's email application with the name, email, and message already filled in. It does not send or save messages on a server.

### Add real institute information

Before publishing, replace placeholder or general copy with verified details, including:

- Address
- Phone number and email address
- Admissions information
- Courses or programs
- Social media links
- School or organization policies

## Browser support

Use a current version of Chrome, Firefox, Safari, or Microsoft Edge.

## Publish with GitHub Pages

1. Push all project files to the repository's `main` branch.
2. Open the repository on GitHub.
3. Go to **Settings** > **Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and the `/ (root)` folder, then save.

GitHub Pages will publish the website as a static site.
