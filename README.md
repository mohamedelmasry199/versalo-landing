# Versalo landing page

A one-page landing page for Versalo, a (fictional) product that translates Shopify stores into 30 languages in one click. Built as the Part 1 practical task for an AI Marketing Engineer role.

Static, single file, no build step, no dependencies, no third-party requests.

## What is in here

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: markup, inline CSS, inline JS, inline SVG logo |
| `og.png` | 1200x630 Open Graph / social preview image |
| `favicon.svg` | Favicon, same mark as the header logo |
| `README.md` | This file |

## The required behaviours

- Headline reads exactly `Sell in 30 languages by Friday`.
- Three benefit blocks, original copy.
- One pricing card: Starter, `$19/month`.
- Signup form with name and email:
  - empty name shows `Enter your name.` next to the field,
  - invalid email shows `Enter a valid email address, like you@store.com.` next to the field,
  - a valid submit hides the form and shows a success message, with no page reload,
  - on success the page runs `window.dataLayer.push({event: "generate_lead", plan: "starter"})` exactly once.
- `<title>`, meta description, `og:title`, `og:description`, `og:image`, `og:type`, `og:url`, Twitter card tags, and a `<link rel="canonical">`.
- Layout holds at 390 px with no horizontal scrolling.
  

## Run it locally

Open `index.html` in a browser. There is nothing to install and no server needed.

## Deploy

Any static host. Upload the five files, or point the host at this directory:

- GitHub Pages: Settings -> Pages -> Source: `Deploy from a branch` -> `main` / `/ (root)`.
- Netlify / Vercel / Cloudflare Pages: import this repository, no build command, publish directory `/`.

## Editing the canonical and social URLs

`index.html` hardcodes the deployed origin in three places: `link rel="canonical"`, `og:url`, and `og:image` / `twitter:image`. If the site moves to a different domain, update those four values so the metadata keeps pointing at the live page.
