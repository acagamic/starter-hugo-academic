# CLAUDE.md - AI Assistant Guide

## Project Overview

This is **The Acagamic** (acagamic.com), an academic portfolio and newsletter site for Lennart Nacke, PhD (Professor of HCI in Games, University of Waterloo). Built with **Hugo** using the **Wowchemy Academic v5** theme via Hugo modules.

## Tech Stack

- **Static site generator**: Hugo (v0.108.0+)
- **Theme**: Wowchemy/Hugo Academic v5 (v5.7.1) via Go modules
- **Deployment**: Netlify (build: `hugo --gc --minify -b $URL`)
- **CMS**: Netlify CMS (optional, branch: main)
- **Module system**: Hugo Modules (Go-based, see `go.mod`)
- **No Node.js** — pure Hugo site

## Repository Structure

```
├── config/_default/       # Hugo configuration (YAML)
│   ├── config.yaml        # Site settings, permalinks, taxonomies
│   ├── params.yaml        # Theme params, SEO, analytics, features
│   ├── menus.yaml         # Navigation menu items
│   └── languages.yaml     # Language/locale settings (en-ca)
├── content/               # All site content (Markdown + YAML frontmatter)
│   ├── _index.md          # Landing page (widget-based)
│   ├── authors/           # Author profiles (admin = superuser)
│   ├── newsletter/        # Blog/newsletter posts (60+ articles)
│   ├── publication/       # Academic publications
│   ├── event/             # Talks and conference presentations
│   ├── guides/            # Educational guides
│   ├── projects/          # Project showcases
│   ├── slides/            # Reveal.js presentation slides
│   └── contact/           # Contact form widget
├── assets/
│   ├── media/             # Site icons, logos, demo images
│   └── scss/custom.scss   # Custom SCSS style overrides
├── data/
│   └── page_sharer.toml   # Social sharing button config
├── layouts/partials/      # Custom template overrides
│   └── site_footer.html   # Custom footer (analytics, language switcher)
├── static/favicon.png     # Favicon
├── go.mod                 # Hugo module dependencies
├── netlify.toml           # Netlify deployment configuration
└── _redirects             # URL redirect rules
```

## Key Configuration

All Hugo config lives in `config/_default/` as YAML files:

- **config.yaml** — Base URL (`https://www.acagamic.com`), language, permalinks, taxonomies (tags, categories, publication_types, authors), image processing
- **params.yaml** — Theme appearance (Minimal theme, large font), SEO (site owner, Twitter), header/footer, search, syntax highlighting, Fathom analytics
- **menus.yaml** — Top navigation links (Home, Newsletter, Writing Course, Contact)

## Content Conventions

### Creating content

Each content piece is a directory with an `index.md` (leaf bundle) or an `_index.md` (branch/section):

```
content/newsletter/my-post/
├── index.md          # Post content with YAML frontmatter
└── featured.jpg      # Optional featured image
```

### Frontmatter format

Content uses YAML frontmatter with fields like:
```yaml
title: "Post Title"
date: 2024-01-15
summary: "Brief description"
authors: ["admin"]
tags: ["tag1", "tag2"]
categories: ["Category"]
draft: false
featured: false
```

### Content types

- **newsletter/** — Blog posts with `date`, `summary`, `tags`, `categories`
- **publication/** — Academic papers with `publication_types` (journal, conference, preprint)
- **event/** — Talks with `date`, `location`, `event` fields
- **slides/** — Reveal.js presentations using slide shortcode syntax

## Build & Development

### Local development
```bash
hugo server        # Start dev server with live reload
```

### Production build
```bash
hugo --gc --minify  # Build with garbage collection and minification
```

### Hugo modules
```bash
hugo mod get -u     # Update all modules
hugo mod tidy       # Clean up go.sum
```

Output goes to `public/` (gitignored).

## Code Style

Per `.editorconfig`:
- **Encoding**: UTF-8, LF line endings
- **Indentation**: 2 spaces (all files)
- **Markdown**: Do not trim trailing whitespace
- **TOML**: Max 100 character line length

## Deployment

- **Platform**: Netlify
- **Hugo version**: 0.108.0 (pinned in `netlify.toml`)
- **Build plugin**: `netlify-plugin-hugo-cache-resources` (caches Hugo resources)
- **Redirects**: Defined in both `netlify.toml` and `_redirects`

## Important Notes

- The theme (Wowchemy v5) is pulled as a Hugo module, not vendored in the repo. Most templates and shortcodes come from the module.
- Only `layouts/partials/site_footer.html` overrides a theme template — edit cautiously as it must stay compatible with the Wowchemy module.
- The `assets/scss/custom.scss` file is the correct place for CSS overrides.
- The landing page (`content/_index.md`) uses Wowchemy's widget system — sections are defined in frontmatter.
- Do not modify `go.sum` manually; use `hugo mod` commands.
