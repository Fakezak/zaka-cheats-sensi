# Zaka Sensi

Zaka Sensi is a responsive Free Fire sensitivity calibration interface. It includes a device-aware preset generator, calibration guidance, FAQ notes, and a TrickSensi-inspired media preview bay with looping video playback.

## Project structure

The repository contains the React source under `client/`, the Vite and TypeScript configuration at the root, and a built static site at the root level through `index.html` and `assets/`. The `site/` directory contains a second copy of the production static output for deployment workflows that expect a dedicated publish directory.

## Local development

Install dependencies with `pnpm install`, then start the development server with `pnpm dev`. The project uses React, Vite, TypeScript, Tailwind CSS, and the bundled UI primitives included in the template.

## Checks and production build

Run `pnpm check` for TypeScript validation. Run `pnpm build` to generate the production output in `dist/public` and bundle the server compatibility entry point.

## GitHub Pages or static hosting

For a simple static deployment, publish the root `index.html`, root `assets/`, and `.nojekyll` file, or publish the contents of `site/`. If deploying from a GitHub project subpath, configure the host to preserve the asset paths or adjust the Vite base path before building.

## Video behavior

The preview video is configured for autoplay, looping, inline playback, and normal sound. Modern browsers may block sound-on autoplay until a visitor interacts with the page; this is a browser policy rather than a code setting.

## License

Add the license appropriate for your project before publishing publicly.
