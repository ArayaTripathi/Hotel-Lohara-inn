# Hotel Lohra Inn - Professional Business Website

A modern, professional website for Hotel Lohra Inn featuring a clean design with blue/white and dark grey/gold color scheme.

## 🌟 Features

- **Responsive Design**: Fully responsive across all devices (desktop, tablet, mobile)
- **Modern UI/UX**: Clean, minimalist design with smooth animations
- **Interactive Elements**:
  - Testimonials slider with auto-play
  - FAQ accordion
  - Portfolio filter gallery
  - Live chat widget
  - WhatsApp floating button
  - Get Quote popup form
- **SEO Friendly**: Semantic HTML structure with meta tags
- **Fast Loading**: Optimized CSS and JavaScript

## 📁 File Structure

```
website/
├── index.html          # Homepage
├── about.html          # About Us page
├── services.html       # Services page
├── portfolio.html      # Portfolio/Projects page
├── contact.html        # Contact page
├── css/
│   └── style.css      # Main stylesheet
├── js/
│   └── script.js      # JavaScript functionality
└── README.md          # This file
```

## 🚀 Getting Started

1. **Open the website**: Simply open `index.html` in your web browser
2. **Local Development**: Use a local server (recommended):
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (http-server)
   npx http-server
   ```
3. **Access**: Navigate to `http://localhost:8000` in your browser

## 🎨 Customization

### Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --primary-color: #1e40af;    /* Blue */
    --secondary-color: #d4af37;  /* Gold */
    --dark-color: #1f2937;        /* Dark Grey */
    --light-color: #f8fafc;       /* Light Grey/White */
}
```

### Contact Information
Update contact details in:
- All HTML files (footer section)
- Contact page (`contact.html`)
- WhatsApp button links
- Google Maps embed URL

### Content
- Edit text content directly in HTML files
- Replace placeholder images with actual photos
- Update service descriptions
- Modify testimonials and FAQ content

### Google Maps
Replace the iframe `src` in `contact.html` with your actual location:
```html
<iframe src="YOUR_GOOGLE_MAPS_EMBED_URL"></iframe>
```

## 📱 Pages Overview

### 1. Home Page (`index.html`)
- Hero banner with CTA
- Key services showcase (4 services)
- Why choose us section
- Testimonials slider
- FAQ section
- Call-to-action

### 2. About Us (`about.html`)
- Mission & Vision
- What makes us unique (6 features)
- Experience & Achievements
- Founder's story
- Leadership team

### 3. Services (`services.html`)
- Detailed service listings:
  - Luxury Accommodation
  - Fine Dining
  - Event Hosting
  - Wellness & Spa
  - Concierge Services

### 4. Portfolio (`portfolio.html`)
- Filterable project gallery
- Statistics showcase
- Project categories

### 5. Contact (`contact.html`)
- Contact form
- Contact information
- Business hours
- Google Maps integration

## 🔧 Features Explained

### Testimonials Slider
- Auto-plays every 5 seconds
- Manual navigation with arrows and dots
- Smooth fade transitions

### FAQ Accordion
- Click to expand/collapse
- Only one item open at a time
- Smooth animations

### Portfolio Filter
- Filter by category (All, Accommodation, Events, Dining, Spa)
- Smooth transitions
- Responsive grid layout

### Live Chat Widget
- Toggle chat box
- Simulated bot responses
- Message history

### WhatsApp Button
- Floating button (bottom-right)
- Direct link to WhatsApp
- Pulse animation

### Get Quote Popup
- Modal popup form
- Service selection dropdown
- Form validation

## 📧 Form Handling

Currently, forms show alert messages. To make them functional:

1. **Backend Integration**: Connect forms to your server/API
2. **Email Service**: Use services like:
   - Formspree
   - EmailJS
   - SendGrid
   - Custom PHP/Node.js backend

Example with EmailJS:
```javascript
// Add EmailJS script
// Update form submission handler in script.js
```

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 Notes

- Replace placeholder phone numbers and emails with actual contact information
- Update Google Maps embed with your hotel's location
- Add real images to replace placeholder icons
- Customize colors to match your brand
- Update social media links in footer
- Add analytics tracking (Google Analytics, etc.)

## 🎯 Next Steps

1. Replace placeholder content with real information
2. Add actual images/photos
3. Set up form backend or email service
4. Update Google Maps location
5. Add Google Analytics
6. Test on multiple devices
7. Deploy to hosting (Netlify, Vercel, GitHub Pages, etc.)

## 📄 License

This website template is created for Hotel Lohra Inn. Customize as needed for your business.

## 💡 Tips

- Use high-quality images (optimize for web)
- Keep content updated regularly
- Test forms regularly
- Monitor website performance
- Ensure mobile responsiveness
- Regular backups recommended

---

**Need Help?** Contact your web developer or refer to the code comments for guidance.

