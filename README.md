# Alamelu Kannan — Portfolio

A responsive, single-page portfolio built with Astro and Tailwind CSS, configured for static deployment to GitHub Pages. Built with care.

## Development

```sh
npm install
npm run dev
```


## Build and preview

```sh
npm run build
npm run preview
```

The production site is generated in `dist/`. The supplied resume is served from `public/resume.pdf`.

## GitHub Pages deployment

The workflow in `.github/workflows/deploy.yml` deploys the site on pushes to `main` or when manually started from the Actions tab. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.