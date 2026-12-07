# Earthquake Survival Manual

[![Deploy Hugo site to Pages](https://github.com/Black-Berry-pi/Earthquake-Manual/actions/workflows/pages.yaml/badge.svg)](https://github.com/Black-Berry-pi/Earthquake-Manual/actions/workflows/pages.yaml)

An Australian-focused earthquake survival guide built with [Hugo](https://gohugo.io/) and the [Hextra](https://imfing.github.io/hextra/) theme.

The manual explains earthquake basics and hazards, preparation, emergency actions, recovery, and safer rebuilding. It includes purpose-built SVG graphics and links to relevant Australian emergency guidance.

## Manual topics

1. Earthquake basics
2. Preparing before an earthquake
3. What to do during an earthquake
4. What to do after an earthquake
5. Emergency survival kit
6. Earthquake hazards
7. Family emergency plan
8. How to rebuild afterwards

## Live site

The site is deployed with GitHub Pages:

https://black-berry-pi.github.io/Earthquake-Manual/

## Local development

Requirements:

- Hugo `0.156.0` or newer
- Go
- Git

Install the project dependencies and start the local server:

```sh
hugo mod tidy
hugo server --disableFastRender -p 1313
```

Open `http://localhost:1313/Earthquake-Manual/` if serving with the repository base path, or follow the URL displayed by Hugo.

Create a production build:

```sh
hugo --gc --minify
```

The generated website is written to `public/`.

## Project structure

- `content/` - Manual pages and Markdown content
- `static/images/` - SVG illustrations and graphics
- `hugo.yaml` - Site configuration and navigation
- `.github/workflows/pages.yaml` - GitHub Pages deployment workflow
- `netlify.toml` - Netlify build configuration

## Deployment

Pushes to the `main` branch automatically build and deploy the site through GitHub Actions.

The workflow:

1. Installs Hugo and Go
2. Builds the site with `hugo --gc --minify`
3. Publishes `public/` to GitHub Pages

Manual deployment is also available from the Actions tab using **Run workflow**.
