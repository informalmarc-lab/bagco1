# Bagco Website

## Overview
A Next.js 14 website for Bagco, a paper bag manufacturing company. Built with TypeScript and Tailwind CSS.

## Project Architecture
- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS with PostCSS/Autoprefixer
- **Pages**: Home, About, Catalog, Gallery, Contact
- **Components**: Navbar, Footer

## Directory Structure
```
app/           - Next.js App Router pages and layouts
components/    - Shared React components (Navbar, Footer)
public/        - Static assets (gallery images)
```

## Running the Project
- **Dev**: `npm run dev` (runs on port 5000, host 0.0.0.0)
- **Build**: `npm run build`
- **Start**: `npm run start`

## Configuration
- `next.config.js` - Next.js config with allowed dev origins for Replit proxy
- `tailwind.config.js` - Tailwind CSS configuration
- `tsconfig.json` - TypeScript configuration
- `postcss.config.js` - PostCSS configuration

## Recent Changes
- 2026-02-22: Configured for Replit environment (port 5000, host 0.0.0.0, allowed dev origins)
