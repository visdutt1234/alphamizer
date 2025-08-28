# Alphamizer Analytics - Next.js Website

This is a Next.js conversion of the original Alphamizer Analytics HTML website. The project maintains the original design and functionality while leveraging modern React and Next.js features.

## Features

- **Modern React Architecture**: Built with Next.js 15 and React 19
- **TypeScript**: Full type safety throughout the application
- **Responsive Design**: Maintains the original responsive design
- **Component-Based**: Modular component structure for maintainability
- **SEO Optimized**: Proper meta tags and structured data
- **Performance**: Optimized images and loading strategies

## Project Structure

```
src/
├── app/
│   ├── layout.tsx          # Root layout with metadata
│   ├── page.tsx            # Main page component
│   └── globals.css         # Global styles
├── components/
│   ├── Navigation.tsx      # Navigation component
│   ├── Hero.tsx           # Hero section
│   ├── Partners.tsx       # Partners section
│   ├── KeyNumbers.tsx     # Key numbers section
│   ├── ClientExperiences.tsx # Client testimonials
│   ├── HowItWorks.tsx     # How it works section
│   ├── WithAlphamizer.tsx     # With Alphamizer section
│   ├── WhyAlphamizer.tsx      # Why Alphamizer section
│   ├── Quote.tsx          # Quote section
│   ├── GetStarted.tsx     # Get started section
│   ├── Footer.tsx         # Footer component
│   ├── RequestDemoModal.tsx # Request demo modal
│   └── ContactUsModal.tsx # Contact us modal
public/
├── css/                   # Original CSS files
├── image/                 # Original images
└── js/                    # Original JavaScript files
```

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## Key Components

### Navigation
- Responsive navigation with mobile menu
- Modal triggers for demo requests and contact
- Smooth scrolling to sections

### Hero Section
- Main headline and call-to-action
- Request demo functionality
- Learn more link with smooth scroll

### Partners Section
- Animated partner logos
- Marquee effect for continuous scrolling
- Responsive grid layout

### Modals
- Request Demo modal with form
- Contact Us modal with form
- Proper accessibility and keyboard navigation

## Styling

The project uses the original CSS files from the HTML version:
- `alphamizer_website_2.webflow.shared.dcda754c9.min.css` - Main styles
- `inline_styles.css` - Custom inline styles

Additional global styles are defined in `globals.css` for Next.js specific optimizations.

## Assets

All original assets (images, CSS, JS) are preserved in the `public` directory:
- Images: `/public/image/`
- CSS: `/public/css/`
- JavaScript: `/public/js/`

## Deployment

The project can be deployed to any platform that supports Next.js:

- **Vercel** (recommended)
- **Netlify**
- **AWS Amplify**
- **Self-hosted**

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is proprietary to Alphamizer Analytics Inc.

## Contact

For questions or support, contact:
- Email: support@alphamizer.io
- Website: https://www.alphamizer.io
# alhpamizer-website
# alhpamizer-website
# alphamizer_website
