# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Docusaurus-based documentation template repository. The main documentation site lives in the `docs/` directory and is built using Docusaurus v3, React, and TypeScript.

## Commands

All commands should be run from the `docs/` directory:

```bash
cd docs
```

### Development

```bash
npm install          # Install dependencies
npm start            # Start development server (localhost:3000)
npm run clear        # Clear cache
```

### Build & Deploy

```bash
npm run build        # Build production site (outputs to build/)
npm run serve        # Serve built site locally
npm run deploy       # Deploy to GitHub Pages
```

### Documentation Utilities

```bash
npm run write-translations    # Generate translation files
npm run write-heading-ids     # Auto-generate heading IDs
npm run docusaurus docs:version X.Y.Z  # Create versioned docs
```

## Architecture

### Core Structure

- **docs/docs/**: Markdown documentation files organized by topic
  - Auto-generated sidebar based on file structure
  - Each file supports frontmatter for metadata (sidebar_position, title, etc.)

- **docs/blog/**: Blog posts in `YYYY-MM-DD-title.md` format
  - Supports authors, tags, and RSS feed generation

- **docs/src/**: Custom React components and pages
  - `pages/`: Custom pages (index.tsx is the homepage)
  - `components/`: Reusable React components
  - `css/custom.css`: Global CSS variables and custom styles

- **docs/static/**: Static assets (images, files) copied to build output

### Configuration Files

- **docusaurus.config.ts**: Main site configuration
  - Site metadata (title, URL, tagline)
  - Theme settings (navbar, footer, colors)
  - Plugin configuration
  - i18n settings (default: Japanese with English support)

- **sidebars.ts**: Sidebar structure configuration
  - Currently set to auto-generate from directory structure
  - Can be manually configured for custom organization

- **tsconfig.json**: TypeScript configuration extending @docusaurus/tsconfig

### Key Features

1. **MDX Support**: Markdown files can include React components
2. **Versioning**: Supports multiple documentation versions
3. **i18n**: Configured for Japanese (default) and English
4. **Dark Mode**: Built-in dark/light theme toggle
5. **Mobile Responsive**: Optimized for all screen sizes

## Working with Documentation

### Creating New Documents

Add markdown files to `docs/docs/`:

```markdown
---
sidebar_position: 1
title: Custom Title
description: Page description
keywords: [keyword1, keyword2]
---

# Page Heading

Content here
```

Files are automatically added to sidebar based on directory structure.

### Creating Blog Posts

Add to `docs/blog/` with date prefix:

```markdown
---
slug: post-slug
title: Post Title
authors: [author-name]
tags: [tag1, tag2]
---

Preview content

{/* truncate */}

Full content
```

### Using React Components in Markdown

Import and use components in `.md` or `.mdx` files:

```mdx
import CustomComponent from '@site/src/components/CustomComponent';

<CustomComponent prop="value" />
```

## Customization Guidelines

### Changing Theme Colors

Edit `docs/src/css/custom.css`:

```css
:root {
  --ifm-color-primary: #2e8555;
  /* Other color variables */
}

[data-theme='dark'] {
  --ifm-color-primary: #25c2a0;
  /* Dark mode colors */
}
```

### Modifying Navigation

Edit navbar/footer in `docs/docusaurus.config.ts` under `themeConfig`.

### Custom Pages

Create React components in `docs/src/pages/`. File name determines URL:
- `index.tsx` → `/`
- `about.tsx` → `/about`
- `docs/intro.md` → `/docs/intro`

## Important Notes

- **Node.js Version**: Requires Node.js >= 20.0
- **Build Output**: Build artifacts go to `docs/build/`
- **Hot Reload**: Development server auto-reloads on file changes
- **Frontmatter**: All markdown files should include frontmatter for proper categorization
- **Sidebar**: Currently using auto-generated sidebar; modify `sidebars.ts` for custom structure
- **Locales**: Site supports Japanese (default) and English; add translations in `i18n/` directory

## Common Development Tasks

When adding new documentation:
1. Create markdown file in appropriate `docs/docs/` subdirectory
2. Add frontmatter with sidebar_position and title
3. Content will automatically appear in sidebar
4. Test with `npm start` before committing

When modifying site configuration:
1. Edit `docs/docusaurus.config.ts`
2. Restart dev server to see changes
3. Verify build with `npm run build`

When deploying:
1. Update URL/baseUrl in config for target hosting
2. Run `npm run build` to verify
3. Deploy via `npm run deploy` or hosting service
