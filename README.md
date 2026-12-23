# Delfin's Website

The source for [delfin.my.id](https://delfin.my.id), a lightweight personal
website and project portfolio. The site is built with plain HTML, CSS, and
JavaScript—there is no build step or package installation.

## Pages

- **Home** (`index.html`): introduction, current work, and contact links.
- **Portfolio** (`portofolio/index.html`): project cards, profile details, and
  social links, populated from JSON.

## Run locally

Serve the repository root over HTTP so the portfolio can fetch its JSON data:

```powershell
py -m http.server 8000
```

Then open:

- Home: <http://localhost:8000/>
- Portfolio: <http://localhost:8000/portofolio/>

Stop the server with `Ctrl+C`. If `py` is not available, use another local
static HTTP server.

## Update portfolio content

Edit [`portofolio/data/data.json`](portofolio/data/data.json). It contains:

- `profile`: name, title, description, location, email, and GitHub URL.
- `socials`: links displayed in the contact section.
- `projects`: portfolio cards. Each project can include a name, description,
  language, category, image URL, status, and repository URL.

Keep the file valid JSON: use double quotes for strings and separate properties
with commas. Project and social entries appear in the order they are listed.

## Project structure

```text
.
├── index.html              # Home page
├── logo/                   # Site logo and local icons
└── portofolio/
    ├── index.html          # Portfolio page
    ├── script.js           # Loads portfolio data and renders the page
    ├── style.css           # Shared site styles
    └── data/
        └── data.json       # Profile, social links, and projects
```

The pages use Font Awesome from a CDN, and project artwork may also be hosted
externally, so an internet connection is needed for those assets.
