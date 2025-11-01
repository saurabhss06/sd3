# Shreeja Digital Technology Website

A modern, professional business website built with Next.js for Shreeja Digital Technology - a company specializing in web design, web development, and digital transformation services.

## 🚀 Features

### Pages
- **Home** - Hero section, services overview, testimonials, and statistics
- **About** - Company mission, vision, story, and core values
- **Services** - Detailed service offerings with features and development process
- **Portfolio** - Project showcase with technology stacks
- **Contact** - Contact form, business information, and Google Maps integration

### Design
- Modern, clean, and professional aesthetic
- Responsive design that works on all devices (mobile, tablet, desktop)
- Custom color scheme:
  - Primary: #0052CC (Blue)
  - Secondary: #00C2A8 (Teal)
  - Accent: #F4F7FA (Light Background)
- Typography: Poppins (headings) + Inter (body text)
- Smooth animations and hover effects
- SEO-friendly structure with meta tags

### Technical Stack
- **Framework**: Next.js 14.2.3
- **UI Components**: shadcn/ui (Radix UI)
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Language**: JavaScript (JSX)

## 📁 Project Structure

```
/app
├── app/
│   ├── page.js              # Home page
│   ├── about/page.js        # About page
│   ├── services/page.js     # Services page
│   ├── portfolio/page.js    # Portfolio page
│   ├── contact/page.js      # Contact page
│   ├── layout.js            # Root layout with navbar and footer
│   └── globals.css          # Global styles and Tailwind imports
├── components/
│   ├── Navbar.jsx           # Navigation component
│   ├── Footer.jsx           # Footer component
│   └── ui/                  # shadcn/ui components
│       ├── button.jsx
│       ├── card.jsx
│       ├── input.jsx
│       ├── textarea.jsx
│       └── badge.jsx
├── lib/
│   └── utils.js             # Utility functions
├── tailwind.config.js       # Tailwind configuration
├── next.config.js           # Next.js configuration
└── package.json             # Dependencies
```

## 🛠️ Setup & Installation

### Prerequisites
- Node.js 18+ 
- Yarn package manager

### Installation Steps

1. **Install Dependencies**
   ```bash
   yarn install
   ```

2. **Run Development Server**
   ```bash
   yarn dev
   ```

3. **Open in Browser**
   - Navigate to `http://localhost:3000`
   - The site will be running with hot reload enabled

### Build for Production

```bash
yarn build
yarn start
```

## 🚢 Deployment

### Vercel (Recommended)
This project is optimized for Vercel deployment:

1. Push your code to GitHub/GitLab/Bitbucket
2. Import the project in Vercel
3. Vercel will auto-detect Next.js and deploy
4. Your site will be live at `your-project.vercel.app`

### Other Platforms
The project can also be deployed to:
- Netlify
- AWS Amplify
- Cloudflare Pages
- Any platform supporting Next.js

## 📝 Customization Guide

### Update Company Information

1. **Contact Details** - Edit in:
   - `/app/components/Footer.jsx`
   - `/app/app/contact/page.js`

2. **Services** - Modify service data in:
   - `/app/app/page.js` (Home page services)
   - `/app/app/services/page.js` (Detailed services)

3. **Projects** - Update portfolio in:
   - `/app/app/portfolio/page.js`

4. **About Content** - Edit company story in:
   - `/app/app/about/page.js`

### Update Colors

Edit `/app/tailwind.config.js`:
```javascript
colors: {
  primary: {
    DEFAULT: "#0052CC",  // Change primary color
    foreground: "#ffffff",
  },
  secondary: {
    DEFAULT: "#00C2A8",  // Change secondary color
    foreground: "#ffffff",
  },
}
```

### Add Logo
Replace the placeholder "S" logo in:
- `/app/components/Navbar.jsx`
- `/app/components/Footer.jsx`

### Update Fonts
Modify fonts in `/app/app/layout.js`:
```javascript
import { YourFont } from "next/font/google";
```

## 📱 Responsive Design

The website is fully responsive with breakpoints:
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## ✨ Key Features

### Navigation
- Sticky navigation bar
- Mobile-friendly hamburger menu
- Smooth scroll to sections
- Active page highlighting

### Forms
- Contact form with validation
- Client-side form handling (currently displays alert)
- Ready to integrate with backend API or email service

### Maps
- Google Maps integration on contact page
- Placeholder coordinates (can be updated)

### SEO
- Meta tags for all pages
- Open Graph tags for social sharing
- Semantic HTML structure
- Optimized for search engines

## 🔧 Future Enhancements

Potential features to add:
- [ ] Backend API for contact form submissions
- [ ] Email notification service (SendGrid/Mailgun)
- [ ] Blog section with CMS integration
- [ ] Real client testimonials with photos
- [ ] Actual project images and case studies
- [ ] Live chat integration
- [ ] Multi-language support
- [ ] Dark mode toggle
- [ ] Analytics integration (Google Analytics)

## 📞 Support

For questions or issues:
- Email: contact@shreejadigitaltech.com
- Phone: +91 1234567890

## 📄 License

This project is built for Shreeja Digital Technology. All rights reserved.

---

Built with ❤️ using Next.js and Tailwind CSS
