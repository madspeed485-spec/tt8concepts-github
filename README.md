# T&T 8 Concepts

Business website for **T&T 8 Concepts**, a web design and development business in Charlotte, NC. We design, build and host websites, web apps, mobile apps and CRMs for small businesses, from first sketch to launch. The site explains the services, shows past work and takes project requests through a contact form and a "Build your idea" page.

**Live site:** https://tnt8concepts.com

![T&T 8 Concepts home page](docs/screenshot.png)

## Tech stack

- [Astro](https://astro.build) (static site, TypeScript config, sitemap integration)
- Vanilla CSS, no CSS framework
- [Web3Forms](https://web3forms.com) for the contact and project forms (the access key is public by design)
- Hosted on GitHub Pages with the custom domain tnt8concepts.com; GitHub Actions builds and deploys on every push to main

## Run it locally

You need [Node.js](https://nodejs.org) 22.12 or newer.

```
npm install
npm run dev
```

Open http://localhost:4321/. Other commands: `npm run build` (builds to `dist/`) and `npm run preview` (serves the build).

## Project layout

```
src/pages/        home page and the "Build your idea" page
src/components/   one file per page section
src/layouts/      shared page shell and form script
src/styles/       global CSS
public/           CNAME, robots.txt
.github/workflows/deploy.yml   build and deploy
```

## Built by

Tony Sofo / T&T 8 Concepts, Charlotte, NC.
