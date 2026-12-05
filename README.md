# Website

A modern, responsive one-page website built with plain HTML, CSS and JavaScript: no frameworks, no dependencies, no build step. Designed to be published directly with GitHub Pages.

The look is based on a midnight-and-electric-blue palette (Midnight, Electric Blue, Ice, White) and the Manrope + Inter type pairing, with the fonts bundled in the project. It includes a fixed header with a mobile menu, services, about, animated numbers, testimonials and a contact section with a form, plus light scroll animations that respect the "reduce motion" setting.

## Features

- Responsive design (desktop, tablet, mobile) with a slide-in mobile menu
- Palette and sizes centralized in CSS variables, easy to change
- Inter and Manrope fonts hosted locally, no external services
- Scroll animations and animated counters, turned off with "reduce motion"
- Contact form ready for Formspree
- Accessible markup: keyboard navigation, visible focus, ARIA attributes

## Structure

```
index.html            → the page (all the text is here)
css/style.css         → the styles (colors and fonts at the top, in the :root variables)
js/main.js            → mobile menu, animations, counters, form
assets/fonts/         → Inter (body text) and Manrope (headings)
assets/img/           → images and favicon
.nojekyll             → needed by GitHub Pages
```

## Palette

| Name          | Color     |
|---------------|-----------|
| Midnight      | `#10243B` |
| Electric Blue | `#315CFF` |
| Ice           | `#E9EDF5` |
| White         | `#FFFFFF` |

To change them, edit the variables at the top of `css/style.css`.

## Adding your content

- **Text**: look for the placeholder text in `index.html` ("… section title", "Service one", "First Last"…) and replace it.
- **Logo**: change the letter `N` and the word `Name` in the header and footer, or use an `<img src="assets/img/logo.svg">`.
- **Images**: put the files in `assets/img/` and replace the "Image" boxes with `<img src="assets/img/name.jpg" alt="description">` (comments in the code show where).
- **Numbers**: in the "By the numbers" section, change the `data-count` attribute (final number) and the label.
- **Google title and description**: in the `<head>` of `index.html`.

## Publishing on GitHub Pages

1. Create a new repository on GitHub and upload all the files (the contents of this folder, not the folder itself).
2. Go to **Settings → Pages**.
3. Under **Source** choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://YOURNAME.github.io/REPO-NAME/`.

From the terminal:

```bash
git init
git add .
git commit -m "First commit"
git branch -M main
git remote add origin https://github.com/YOURNAME/REPO-NAME.git
git push -u origin main
```

## Making the contact form work

GitHub Pages has no server, so the form can't send emails on its own. Free solution:

1. Sign up at [formspree.io](https://formspree.io) and create a form.
2. In `index.html` change `action="#"` to `action="https://formspree.io/f/YOUR_ID"`.

The JavaScript already sends the data and shows the confirmation message.

## Previewing locally

If you open `index.html` by double-clicking it, the browser may block the fonts. To see it exactly as it will look online, start a small local server from the project folder:

```bash
python3 -m http.server
```

then open `http://localhost:8000`.

## Fonts

Inter and Manrope are released under the SIL Open Font License, so they can be bundled with the site.
