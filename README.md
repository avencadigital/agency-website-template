<p align="center">
  <img src="./PREVIEW.webp" alt="Preview of the Multi-Purpose Agency Template" width="100%" />
</p>

# Multi-Purpose Agency Template -- Digital Marketing, Freelancer, Automation & More

This is a modern and fully customizable web template designed for digital marketing agencies, AI/automation specialists, freelancers, SaaS companies, consulting firms, and various professional services. Built with a powerful tech stack, this template offers a seamless and high-performance user experience, making it easy to attract and engage clients across multiple industries.

![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=Vite&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Biome](https://img.shields.io/badge/Biome-60A5FA?style=for-the-badge&logo=biome&logoColor=white)

[Live Demo](https://agency-website-template-vite.vercel.app/) • [Get Now on Gumroad](https://avencadigital.gumroad.com/l/digital-agency-website) • [Feature Request](../../issues/new?template=feature_request.md) • [Report a Bug](../../issues/new?template=bug_report.md)

## Repository Purpose

This GitHub repository is used as a public marketing page for the template and as a central place for issue tracking and feature requests.

- The full source code is **not** distributed in this repository.
- The production-ready codebase is available only through Gumroad purchase.
- GitHub Issues are welcome for bug reports, suggestions, and feature requests related to the template.

[Get Now on Gumroad](https://avencadigital.gumroad.com/l/digital-agency-website)

## Key Features

- **AI-Ready Documentation:** The codebase includes [`CLAUDE.md`](./CLAUDE.md) and [`AGENTS.md`](./AGENTS.md) files with architecture details, commands, and coding conventions, plus an [`instructions/`](./instructions/) folder with 16 step-by-step customization guides — so AI agents and LLMs can understand and modify the code effectively.
- **Modern Tech Stack:** Built with React, Vite, TypeScript, and Tailwind CSS for a fast, scalable, and developer-friendly experience.
- **Advanced UI/UX:** A clean, intuitive, and fully responsive design that looks great on any device.
- **Modular Architecture:** The component-based structure makes it easy to customize, extend, and scale the application to fit your needs.
- **Multi-Language Support:** Integrated multi-language support powered by React Context, allowing you to easily add new languages and reach a global audience.
- **Built-In Link Page:** Includes a dedicated `/links` route for a compact link tree style page, useful for social bios, campaigns, and personal brand hubs.
- **Industry Flexible:** Designed to work seamlessly for marketing agencies, freelancers, automation specialists, SaaS businesses, consultants, and more with minimal customization required.
- **SEO Optimized:** Built-in SEO features and meta tags to improve search engine visibility and ranking.
- **Performance Focused:** Optimized for speed and performance with lazy loading, efficient bundling, and optimized assets.

## Tech Stack

- React 19
- Vite 8
- TypeScript
- Tailwind CSS 4 via `@tailwindcss/vite`
- Biome for linting and formatting

## Perfect For

- Agencies in General
- Digital Marketing
- Freelance Professionals
- AI & Automation Specialists
- SaaS Companies
- Consulting Firms
- Professional Services
- Creative Studios
- Technology Companies
- E-commerce Businesses
- Portfolio Websites

## Demo

- Live website: [agency-website-template-vite.vercel.app](https://agency-website-template-vite.vercel.app/)
- Full source code: [Buy on Gumroad](https://avencadigital.gumroad.com/l/digital-agency-website)

## Project Structure

The project follows a modular structure to keep the codebase clean and maintainable:

```
/
├── components/       # Reusable UI components and sections
├── config/           # Site, content, portfolio, and technology configuration
├── context/          # React context providers
├── hooks/            # Custom React hooks
├── instructions/     # AI-ready customization guides (16 detailed files)
├── public/           # Static assets and generated SEO files (images, fonts, etc.)
├── scripts/          # Build-time asset generation scripts
├── services/         # Analytics, webhook, and form integrations
├── src/              # Global styles
├── App.tsx           # Main application component
├── index.tsx         # Application entry point
├── vite.config.ts    # Vite + Tailwind plugin configuration
├── biome.json        # Biome lint/format configuration
└── package.json      # Dependencies and scripts
```

## Development

```bash
pnpm install
pnpm dev
```

Available scripts:

- `pnpm dev` - Start the Vite dev server
- `pnpm build` - Build the app and generate SEO/static assets
- `pnpm preview` - Preview the production build locally
- `pnpm type-check` - Run TypeScript checks
- `pnpm lint` - Run Biome checks
- `pnpm lint:fix` - Apply Biome fixes
- `pnpm format` - Format files with Biome
- `pnpm format:check` - Check formatting without writing
- `pnpm build:assets` - Generate assets only (`robots.txt`, `sitemap.xml`, favicons, `llm.txt`)
- `pnpm validate` - Run type-check and production build

## Customization

### Content Management

All content is managed through the `/config/content` folder. Content is organized by language files (e.g., `en.ts`, `de.ts`) making it easy to update text, modify existing content, or add new content sections without touching the component code.

### Language Support

The application features a robust multilingual system powered by React Context. You can easily add new languages by creating additional language files in the `/config/content` directory and updating the language configuration in `/config/index.ts`.

### Theme Customization

The application's theme is configured in [`src/index.css`](./src/index.css) using Tailwind CSS 4 `@theme` tokens and CSS variables. Update colors, fonts, spacing tokens, and animations there to match your brand identity.

### Component Customization

The UI is built with a set of reusable components located in the `/components` folder. You can easily create new components or modify existing ones to fit your specific requirements while maintaining consistency across the application.

## Issues and Feature Requests

This repository is the public channel for collecting feedback about the template.

- Use [GitHub Issues](../../issues) to report bugs, request features, or suggest improvements.
- When opening an issue, include clear reproduction steps, expected behavior, and screenshots when relevant.
- Feature requests should describe the use case and why the improvement would be valuable to other buyers.
- Purchase and licensing questions should be directed to the Gumroad page.

If you want access to the complete codebase, purchase the template here:

- [Buy Now on Gumroad](https://avencadigital.gumroad.com/l/digital-agency-website)

## Get Full Source Code

To access the complete source code and start customizing your template, purchase it on Gumroad. The full version includes all components, configurations, and documentation needed to build your professional website.

[Buy Now on Gumroad](https://avencadigital.gumroad.com/l/digital-agency-website)

## License

This project is proprietary and cannot be reproduced or distributed without permission.
