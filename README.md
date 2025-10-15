# MKS Rural Services Website

A modern, responsive website for MKS Rural Services - a family-owned refrigeration and HVAC company serving the Lockyer Valley, Somerset Region, and greater Queensland. Built with Astro 5, React, TypeScript, and Tailwind CSS.

![MKS Rural Services Preview](./preview.png)

## Getting Started

To get started with this project, follow these steps:

1. Clone the repository:
```bash
git clone https://github.com/yourusername/MKSRuralWebsite.git
```

2. Navigate to the project directory:
```bash
cd astro-audit-pro-theme-mks
```

3. Install the dependencies:
```bash
npm install
```

4. Start the development server:
```bash
npm run dev
```

The development server will start at `http://localhost:4321`. Any changes you make to the code will be automatically reflected in the browser.

## Project Structure

The project structure is organized as follows:

```bash
astro-audit-pro-theme-mks/
├── src/
│ ├── components/
│ │ ├── MksApp.jsx          # Main application component
│ │ ├── layout/
│ │ ├── sections/
│ │ └── ui/                 # Reusable UI components
│ ├── layouts/
│ │ └── main.astro          # Main layout component
│ ├── pages/
│ │ ├── index.astro         # Homepage
│ │ ├── about.astro         # About page
│ │ ├── pricing.astro       # Pricing page
│ │ ├── contact.astro       # Contact page
│ │ ├── testimonials.astro  # Customer testimonials
│ │ ├── success-stories.astro
│ │ ├── careers.astro       # Career opportunities
│ │ ├── blog.astro          # Blog/News
│ │ ├── help-center.astro   # Help and support
│ │ ├── faq.astro           # Frequently asked questions
│ │ └── ...                 # Additional pages
│ ├── styles/
│ │ └── global.css          # Global styles
│ └── lib/
│   └── utils.ts            # Utility functions
├── public/                  # Static assets (images, icons)
├── tailwind.config.mjs     # Tailwind CSS configuration
├── astro.config.mjs        # Astro configuration
├── tsconfig.json           # TypeScript configuration
└── package.json            # Project dependencies
```

- `src/components/`: React components for the website
- `src/layouts/`: Layout templates for consistent page structure
- `src/pages/`: All website pages (routes automatically generated from files)
- `src/styles/`: Global CSS and styling
- `src/lib/`: Shared utilities and helper functions
- `public/`: Static assets served directly

## Key Features

1. **Service Information**
   - Refrigeration repair and installation
   - Air conditioning services
   - HVAC maintenance
   - Emergency service availability
   - Coverage areas: Lockyer Valley, Somerset Region, and greater Queensland

2. **Business Showcase**
   - About the family-owned business
   - Success stories and case studies
   - Customer testimonials
   - Service area information

3. **Customer Resources**
   - FAQ section
   - Help center
   - Blog with industry insights and tips
   - Contact forms
   - Career opportunities

4. **Modern Web Technology**
   - Fast, static-first architecture with Astro 5
   - Interactive React components
   - Responsive design with Tailwind CSS
   - Optimized for performance and SEO

## Customization

### Styling

The project uses Tailwind CSS for styling. You can customize the theme by editing `tailwind.config.mjs`:

- Colors
- Typography
- Spacing
- Breakpoints
- Custom utilities

### Components

Components are built using React and can be customized by editing the corresponding files in `src/components/`. Each component is self-contained with its own styles and logic.

## Building for Production

To build the project for production:
```bash
npm run build
```

This generates optimized files in the `dist/` directory.

## Technology Stack

- **Framework**: Astro 5
- **UI Library**: React 19
- **Styling**: Tailwind CSS 4
- **Language**: TypeScript
- **Build Tool**: Vite

## Deployment

The project can be deployed to any static hosting platform:

1. Build the project using `npm run build`
2. Deploy the `dist/` directory to your preferred platform:
   - Netlify
   - Vercel
   - GitHub Pages
   - AWS S3
   - Cloudflare Pages

## Available Scripts

- `npm run dev` - Start development server at http://localhost:4321
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally

## Contributing

If you'd like to contribute to this project, please follow these steps:

1. Fork the repository
2. Create a new branch for your feature (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Learn More

- [Astro Documentation](https://docs.astro.build/)
- [React Documentation](https://react.dev/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

## License

This project is for MKS Rural Services. All rights reserved.

## Contact

For questions about this website or MKS Rural Services:
- Visit the contact page on the website
- Check out the Help Center for support
