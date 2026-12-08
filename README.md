# Partner+ website demo
This page is an independent portfolio concept redesign and is not the official site

An Astro 7 site using Astro components for the page, interactive mega menu, and case study carousel, Tailwind CSS 4 through the Vite plugin, GSAP with ScrollTrigger for motion, and Swiper for case studies.

The homepage route at `src/pages/index.astro` composes one Astro component per page section. `src/layouts/SiteLayout.astro` provides the document shell and a default `<slot />` for page content.

## Start locally

```sh
npm install
npm run dev
```

## Content and media

Homepage copy and the original Partner+ logo, mission, approach, expertise, whitepaper, and plus mark are referenced in `src/data/site.js` and the page markup. Unsplash photos are temporary image placeholders for the hero and case study cards; replace those URLs in `src/data/site.js` when final photography is available.
