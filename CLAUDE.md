# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Nuxt 3 application that provides a Unicode text converter tool. The application converts standard text into various Unicode character sets (mathematical bold, script, circled, negative circled, Asian fullwidth, etc.) and displays them for easy copy-paste functionality.

## Common Commands

```bash
# Install dependencies
npm install

# Development server (http://localhost:3000)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Generate static site
npm generate
```

## Architecture

### Core Functionality

The text conversion logic is centralized in [pages/index.vue](pages/index.vue) which:
- Takes user input from a textarea
- Maps characters through Unicode conversion tables defined in [assets/db.ts](assets/db.ts)
- Generates an array of converted text variants using the `helper()` function
- Each conversion table in `db.ts` exports character mappings (e.g., `a: "𝒶"`)

### Components

- **[FontRow.vue](components/FontRow.vue)**: Displays each converted text variant with a copy-to-clipboard button. Uses CSS masking for the copy icon and includes a bounce animation on copy.

### Internationalization (i18n)

The app supports 5 languages (en, de, es, fr, zh-CN):
- Configuration: [nuxt.config.ts](nuxt.config.ts) with `@nuxtjs/i18n` module
- Runtime config: [i18n.config.ts](i18n.config.ts)
- Translation files: `i18n/locales/*.json`
- The language switcher in [app.vue](app.vue) uses RouterLink with locale paths
- SEO metadata and structured data (JSON-LD) are defined per-locale in [pages/index.vue](pages/index.vue)

### Styling

- Uses Tailwind CSS via `@nuxtjs/tailwindcss` module
- Custom font sizes and the `.formatted-text` utility class defined in [tailwind.config.js](tailwind.config.js)
- Base styles in [assets/index.css](assets/index.css)

### Layout Structure

[app.vue](app.vue) provides the root layout with:
- Language switcher header
- Google AdSense integration slots
- Footer with navigation links
- Service worker unregistration on load (legacy cleanup)
- Canonical URL management via `useHead()`

### URL Query Parameters

The app uses `?text=` query parameter to pre-populate the input field ([pages/index.vue:86-88](pages/index.vue#L86-L88)). When input changes, the URL is updated via `router.replace()`.

### Character Conversion Details

Text conversion happens reactively in a computed property ([pages/index.vue:101-130](pages/index.vue#L101-L130)):
1. Input split into character array
2. Each character mapped through conversion tables from `assets/db.ts`
3. Special variants for reversed text (charsets "sa" and "sb")
4. Additional transformations for underlined, bracketed variants
5. Combining diacritical marks for strikethrough/underline effects

## Key Files

- [pages/index.vue](pages/index.vue) - Main converter page with conversion logic
- [assets/db.ts](assets/db.ts) - Unicode character mapping tables (exported objects per charset)
- [components/FontRow.vue](components/FontRow.vue) - Converted text display with copy functionality
- [app.vue](app.vue) - Root layout with header, footer, ads integration
- [nuxt.config.ts](nuxt.config.ts) - Nuxt configuration including i18n, Tailwind, and prerendering settings
