
![Fern Blogger template]([[https://example.com "Puppy sleeping"](https://raw.githubusercontent.com/LayoutsHub/fern-blogger-template/refs/heads/main/fern.webp)](https://raw.githubusercontent.com/LayoutsHub/fern-blogger-template/refs/heads/main/fern.webp))

![Fern Blogger Template]([[https://vishalchopra666.blogspot.com](https://raw.githubusercontent.com/LayoutsHub/fern-blogger-template/refs/heads/main/fern.webp) "Fern Blogger Template"](https://raw.githubusercontent.com/LayoutsHub/fern-blogger-template/refs/heads/main/fern.webp))

# Fern — Blogger Theme

A clean, minimal Blogger theme for developer blogs: emerald accent on zinc grey, light/dark mode, and a layout cloned from [victoreke.com](https://victoreke.com/)'s blog.

## Features

- **Blog list as homepage** — compact horizontal post cards (cover left, text right) with date + read time
- **Post layout** — 75/25 article/sidebar grid; sidebar has Written By, Tags, Share buttons (no sticky)
- **Dark mode** — follows system preference, toggle in header, saved in localStorage
- **Read time** — auto-calculated per post
- **SEO** — OG/Twitter meta plus JSON-LD: WebSite + SearchAction (home), BlogPosting + BreadcrumbList (posts), Blog + blogPost list (index)
- **Blogger comments** — full stock comment chain, works out of the box
- **Responsive** — cards stack vertically on mobile

## Install

1. Blogger → **Theme** → ⋮ → **Edit HTML**
2. Select all, paste `eke-blog-theme.xml`, **Save**
3. Hard-refresh your blog

If posts ever render blank: define all includes / re-add the **Blog Posts** gadget in **Layout** (the main section is editable).

## Customize

- **Colors, fonts, container widths** — `:root` variables at the top of `b:skin`
- **Nav links** — hardcoded in the header (`Home`, `About` → `p/about.html`); edit the `<nav>` markup
- **Hero description** — falls back to your blog's search description; set it in Settings → Meta tags
- **Footer** — plain markup, edit directly

## Notes

- Fonts: Inter, JetBrains Mono, Caveat (Google Fonts)
- Read time is approximate (~200 wpm) and degrades gracefully if JS is off

- Built on the hardened starter kit in `theme-starter-kit/` (boilerplate + workflow + prompt)

## Credits

Design inspired by [victoreke.com](https://victoreke.com/) by Victor Eke. Head/OG scaffolding adapted from [Soham-Wani's boilerplate](https://github.com/Soham-Wani). Theme assembled by Vishal Chopra.
