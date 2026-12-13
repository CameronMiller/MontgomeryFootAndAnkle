# Montgomery Foot and Ankle Centre, P.C.

A static website for Montgomery Foot and Ankle Centre, P.C., the podiatry practice of Dr. James P. Montgomery in Greensburg, Pennsylvania.

The pages are general information about the office: services, education and credentials, and how to call or visit. They are not medical advice. Patients should call the office about their own care. The site does not collect health information.

## Open it locally

There is no build step and no package install. Clone this repository and open `index.html` in a browser.

```sh
git clone https://github.com/CameronMiller/montgomery-foot-and-ankle.git
cd montgomery-foot-and-ankle
```

Then open `index.html`:

- macOS: `open index.html`
- Linux: `xdg-open index.html`
- Windows: open `index.html` from File Explorer

The pages use relative links, so they work from the file system and from a web server.

| File | Page |
| --- | --- |
| `index.html` | Home |
| `services.html` | Services |
| `about.html` | About, education, and credentials |
| `contact.html` | Contact |

Shared styles are in `css/styles.css`.

## GitHub Pages

`.nojekyll` is in the repository root so GitHub Pages can serve these HTML and CSS files as they are, without running Jekyll. GitHub Pages is not turned on for this repository.
