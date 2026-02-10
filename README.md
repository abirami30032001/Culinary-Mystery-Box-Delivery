# Mystery Flavor Box - Culinary Mystery Box Delivery HTML Template

![Mystery Flavor Box](https://img.shields.io/badge/Version-1.0.0-orange) ![License](https://img.shields.io/badge/License-MIT-blue) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

A premium, experience-driven e-commerce HTML template designed for culinary mystery box subscription services. Built with modern web standards, featuring a sophisticated user dashboard, dark mode, RTL support, and mobile-first responsive design.

---

## 🎁 Features

### Core Features
- ✅ **Fully Responsive** - Mobile-first design optimized for all devices
- 🌓 **Dark/Light Mode** - Automatic theme detection with manual toggle
- 🌍 **RTL Support** - Full right-to-left language compatibility (Arabic, Hebrew)
- ♿ **WCAG 2.1 AA Compliant** - Accessible to all users
- 🎨 **Distinctive Design** - Warm, inviting color palette with elegant typography
- ⚡ **Performance Optimized** - Fast loading with lazy-loaded images
- 🎯 **SEO Ready** - Semantic HTML with proper meta tags

### User Dashboard
- 📊 **Subscription Management** - View, pause, skip, or cancel subscriptions
- 🎁 **Mystery Box Reveal** - Interactive reveal feature with confetti animation
- 📦 **Delivery Tracking** - Real-time package tracking timeline
- 📖 **Recipe Library** - Access to exclusive recipes with video tutorials
- 👥 **Community Feed** - Share creations and interact with other members
- 🏆 **Rewards System** - Points, achievements, and redemption features
- 📅 **Box History** - View all past boxes and themes

### Design System
- **Typography**: Playfair Display (headings) + Outfit (body)
- **Color Palette**: Warm oranges, fresh greens, vibrant accents
- **Components**: Buttons, cards, forms, modals, notifications
- **Animations**: Smooth transitions, hover effects, scroll animations
- **Icons**: Emoji-based (customizable to icon libraries)

---

## 📁 File Structure

```
culinary-mystery-box/
├── assets/
│   ├── css/
│   │   ├── style.css          # Main stylesheet
│   │   ├── dashboard.css      # Dashboard-specific styles
│   │   ├── dark-mode.css      # Dark theme overrides
│   │   └── rtl.css            # RTL language support
│   ├── js/
│   │   ├── main.js            # Core JavaScript functionality
│   │   └── dashboard.js       # Dashboard interactions
│   ├── images/                # Image assets (placeholder)
│   └── fonts/                 # Custom fonts (if needed)
├── pages/
│   ├── index.html             # Home page
│   ├── dashboard.html         # User dashboard
│   ├── about.html             # About us page
│   ├── how-it-works.html      # Process explanation (to be created)
│   ├── boxes.html             # Subscription plans (to be created)
│   ├── recipes.html           # Recipe library (to be created)
│   ├── blog.html              # Blog/stories (to be created)
│   ├── contact.html           # Contact page (to be created)
│   ├── login.html             # Login/register (to be created)
│   └── 404.html               # Error page (to be created)
├── documentation/
│   └── customization-guide.md
└── README.md
```

---

## 🚀 Quick Start

### Installation

1. **Download the template**
   ```bash
   # Extract the ZIP file or clone the repository
   unzip culinary-mystery-box.zip
   cd culinary-mystery-box
   ```

2. **Open in your browser**
   ```bash
   # Simply open index.html in your browser
   open pages/index.html
   # or for live server (recommended)
   python -m http.server 8000
   ```

3. **Start customizing**
   - Edit colors in `assets/css/style.css` (CSS Variables)
   - Replace placeholder images in HTML files
   - Modify content in HTML pages
   - Customize JavaScript behavior in `assets/js/`

---

## 🎨 Customization Guide

### Colors

All colors are defined as CSS variables in `assets/css/style.css`:

```css
:root {
    --primary-color: #D97706;      /* Main brand color */
    --secondary-color: #059669;    /* Secondary accent */
    --accent-color: #DC2626;       /* Call-to-action color */
    --background: #FFFBF5;         /* Page background */
    --surface: #FFFFFF;            /* Card backgrounds */
    --text-primary: #1F2937;       /* Main text */
    --text-secondary: #6B7280;     /* Secondary text */
}
```

**To change the color scheme:**
1. Open `assets/css/style.css`
2. Locate the `:root` section
3. Replace hex values with your brand colors
4. Save and refresh browser

### Typography

**Current fonts:**
- Display: Playfair Display (serif) - For headings
- Body: Outfit (sans-serif) - For body text

**To change fonts:**
1. Update Google Fonts link in HTML `<head>`:
   ```html
   <link href="https://fonts.googleapis.com/css2?family=YourFont&display=swap" rel="stylesheet">
   ```
2. Update CSS variables:
   ```css
   --font-display: 'YourDisplayFont', serif;
   --font-body: 'YourBodyFont', sans-serif;
   ```

### Images

Replace placeholder images with your own:
1. Upload images to `assets/images/`
2. Update image paths in HTML files
3. Recommended image sizes:
   - Hero images: 1200x800px
   - Box cards: 500x600px
   - Recipe images: 400x300px
   - Team photos: 150x150px

### Content

All content is in HTML files. Simply edit the text between tags:
```html
<h1 class="hero-title">Your Custom Title</h1>
<p class="hero-description">Your custom description text.</p>
```

---

## 📱 Responsive Breakpoints

```css
Mobile:  < 640px   (Phones)
Tablet:  640-1024px (Tablets)
Desktop: 1024-1280px (Laptops)
Large:   > 1280px  (Desktops)
```

---

## 🌓 Dark Mode

Dark mode is automatically detected based on system preferences and can be toggled manually.

**Features:**
- Automatic detection via `prefers-color-scheme`
- Manual toggle button in navigation
- Persistent preference (saved to localStorage)
- Smooth transitions between themes

**Implementation:**
```javascript
// Theme is stored in localStorage as 'theme'
// Values: 'light' or 'dark'
// Toggle via button with id="themeToggle"
```

---

## 🌍 RTL Support

Full support for right-to-left languages (Arabic, Hebrew, etc.)

**To enable RTL:**
```html
<html lang="ar" dir="rtl">
```

All layouts automatically adjust:
- Text alignment
- Navigation order
- Grid layouts
- Floating elements

---

## ✨ Dashboard Features

### Mystery Box Reveal
Interactive reveal feature with confetti animation:
```javascript
// Triggered by clicking "Reveal Theme" button
// State saved to localStorage
// Includes confetti celebration effect
```

### Subscription Management
- Pause subscription
- Skip monthly box
- Change plan
- Cancel subscription
- All with confirmation modals

### Delivery Tracking
Visual timeline showing:
- Order confirmed
- Box packed
- In transit
- Delivered

### Rewards & Achievements
- Points balance
- Progress bar to next reward
- Unlockable achievement badges
- Redemption system

---

## 🔧 Technical Specifications

### HTML
- Semantic HTML5 markup
- ARIA labels for accessibility
- Proper heading hierarchy (H1-H6)
- Meta tags for SEO

### CSS
- CSS Variables for theming
- Flexbox and CSS Grid layouts
- Mobile-first media queries
- Smooth animations and transitions
- BEM-inspired class naming

### JavaScript
- Vanilla JavaScript (ES6+)
- No dependencies required
- Modular code structure
- Event delegation
- LocalStorage for persistence

### Performance
- Lazy-loaded images
- Optimized animations (CSS-only where possible)
- Minimal JavaScript
- Compressed assets ready for production

### Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

---

## 📋 Integration Points

### Payment Gateways
Ready for integration with:
- Stripe
- PayPal
- Square

Placeholder buttons included in subscription pages.

### Email Services
Form-ready for:
- Mailchimp
- ConvertKit
- Formspree
- Netlify Forms

### Analytics
Add your tracking code to `<head>`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
```

---

## 🎯 Use Cases

This template is perfect for:
- 📦 Mystery box subscription services
- 🍽️ Meal kit delivery companies
- 🎁 Curated gift box businesses
- 🌍 International food discovery platforms
- 👨‍🍳 Chef-curated ingredient boxes
- 🏪 Specialty food e-commerce

---

## 📝 Pages Included

### Completed Pages
- ✅ **Home** - Hero, features, testimonials, CTA
- ✅ **Dashboard** - Full user management dashboard
- ✅ **About** - Company story, team, values

### To Be Created
- ⏳ **How It Works** - Process explanation
- ⏳ **Boxes** - Subscription plans and pricing
- ⏳ **Recipes** - Recipe library with filtering
- ⏳ **Blog** - Articles and stories
- ⏳ **Contact** - Contact form with map
- ⏳ **Login/Register** - Authentication pages
- ⏳ **404** - Custom error page

---

## 🛠️ Development Tips

### Local Development
```bash
# Use Python's built-in server
python -m http.server 8000

# Or use Node.js http-server
npx http-server -p 8000

# Or use VS Code Live Server extension
```

### Testing
- Test in multiple browsers
- Check responsive design on different devices
- Validate HTML: https://validator.w3.org/
- Test accessibility: WAVE tool or Lighthouse

### Optimization
Before going live:
1. Compress images (use TinyPNG or ImageOptim)
2. Minify CSS and JavaScript
3. Add WebP image format support
4. Configure caching headers
5. Add CDN for assets

---

## 📜 Credits

### Fonts
- **Playfair Display** - Google Fonts (Claus Eggers Sørensen)
- **Outfit** - Google Fonts (Rodrigo Fuenzalida)

### Images
- Placeholder images from Unsplash.com
- Avatar images from Pravatar.cc

### Icons
- Emoji-based icons (Unicode)
- Easily replaceable with Font Awesome, Heroicons, or Lucide

---

## 📄 License

MIT License - Free for personal and commercial use

Copyright (c) 2026 Mystery Flavor Box Template

Permission is hereby granted, free of charge, to any person obtaining a copy of this template to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies.

---

## 🤝 Support

For questions, customization help, or bug reports:
- 📧 Email: support@mysteryflavor.com (placeholder)
- 📖 Documentation: See `/documentation` folder
- 💬 Community: Join our Discord (placeholder)

---

## 🔄 Version History

### Version 1.0.0 (February 2026)
- ✅ Initial release
- ✅ Home page with hero, features, testimonials
- ✅ Full dashboard with subscription management
- ✅ About page with team and values
- ✅ Dark mode and RTL support
- ✅ Mobile-responsive design
- ✅ Interactive JavaScript features

---

## 🎨 Design Philosophy

This template follows a **warm, inviting, and experience-driven** design approach:

- **Distinctive Typography**: Playfair Display brings elegance and sophistication
- **Warm Color Palette**: Orange and green create an appetizing, natural feel
- **Generous Spacing**: Clean layouts with breathing room
- **Subtle Animations**: Smooth transitions that enhance UX without distraction
- **Focus on Mystery**: Visual elements that build anticipation and excitement

---

## 📚 Additional Resources

### Recommended Tools
- **Image Editing**: Figma, Photoshop, Canva
- **Code Editor**: VS Code, Sublime Text
- **Testing**: BrowserStack, Chrome DevTools
- **Performance**: Google Lighthouse, PageSpeed Insights

### Learning Resources
- CSS Grid: https://cssgrid.io
- Flexbox: https://flexboxfroggy.com
- Accessibility: https://www.w3.org/WAI/WCAG21/quickref/

---

**Built with ❤️ for culinary adventurers worldwide**

🎁 Mystery Flavor Box - Unbox Culinary Mystery Every Month
