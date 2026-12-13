# NFT Preview Card

A static React page built with Vite.

## Deploy to Cloudflare Pages

This project is a static site; it does not need a server or environment variables.

### Git-connected deployment

1. Push this project to a GitHub or GitLab repository.
2. In the Cloudflare dashboard, open **Workers & Pages** and create a **Pages** application connected to that repository.
3. Use these build settings:
   - Framework preset: **Vite**
   - Build command: `npm run build`
   - Build output directory: `dist`
   - Root directory: `/` (the repository root)
4. Save and deploy. Cloudflare will build and deploy the site, and future pushes to the selected branch will trigger new deployments.

### Build locally

To create the production files locally:

```sh
npm install
npm run build
```

The generated site is in `dist`. You can upload that directory using Cloudflare Pages' Direct Upload flow instead of connecting a Git repository.
