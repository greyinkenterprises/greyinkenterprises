# GreyInkEnterprises — GitHub Pages

A static HTML/CSS/JavaScript website. No framework, package installation, or build step is required. The site uses Montserrat from Google Fonts.

## Publish with GitHub Pages

1. Sign in to GitHub and create a **new public repository** (for example, `greyinkenterprises`).
2. Extract this ZIP file. Upload the **contents** of the extracted folder to the repository root. The `index.html` file and `.github` folder must be at the top level of the repository. Make sure hidden files such as `.nojekyll` and `.github` are included.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment → Source**, select **GitHub Actions**.
5. Open the **Actions** tab. The workflow named **Deploy static site to GitHub Pages** will run after you push to the `main` branch. If it does not start automatically, open it and select **Run workflow**.
6. When the workflow finishes successfully, open **Settings → Pages** to find your published website URL.

Every subsequent push to `main` automatically republishes the site. You can also trigger a deployment manually from the Actions tab.

## Important repository layout

The repository root should look like this:

```text
.
├── .github/
│   └── workflows/
│       └── pages.yml
├── .nojekyll
├── assets/
├── favicon.ico
├── index.html
└── README.md
```

Do not upload the enclosing folder as an extra directory. `index.html` must be in the repository root for this workflow.

## Custom domain and search metadata

The supplied project did not confirm a final domain, so the canonical URL and absolute Open Graph URL/image have intentionally been left out rather than pointing visitors and search engines at an assumed domain. Once the website is published and you know its final URL, add a canonical link and absolute `og:url` and `og:image` URLs in `index.html`. For a custom domain, configure it under **Settings → Pages → Custom domain**, follow GitHub's DNS instructions at your domain registrar, and then add the canonical and social-sharing URLs using that domain.

## Run locally

From this folder, run either command:

```bash
python -m http.server 8000
```

or

```bash
npx serve .
```

Then open the local address printed by the command (usually `http://localhost:8000`).

## Notes

- This is a static site; no secrets, environment variables, build command, or backend are needed.
- The contact links use `mailto:greyinkenterprises@gmail.com`.
- The supplied logo is retained; the visual design was reworked around its grey-and-black palette.
- GitHub Pages deployment is handled by `.github/workflows/pages.yml`.
