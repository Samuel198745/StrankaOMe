# About Me - Static Website

A modern, responsive HTML/CSS/JavaScript static website for showcasing your personal brand and skills.

## Features

✨ **Modern Design**
- Clean, professional layout with gradient accents
- Smooth animations and transitions
- Fully responsive for mobile, tablet, and desktop

📱 **Responsive Layout**
- Mobile-first design approach
- Optimized for all screen sizes
- Hamburger-ready structure for future mobile menu

🎨 **Sections Included**
- **Navigation Bar** - Sticky navigation with smooth scrolling
- **Hero Section** - Eye-catching introduction
- **About Me** - Personal description and image placeholder
- **Skills** - Showcase your expertise in organized cards
- **Contact** - Multiple ways to reach you (Email, GitHub, LinkedIn, Twitter)
- **Footer** - Copyright information

⚡ **Interactive Elements**
- Smooth scrolling navigation
- Hover effects on buttons and cards
- Intersection Observer animations
- Active navigation state tracking

## File Structure

```
StrankaOMe/
├── index.html      # Main HTML file
├── styles.css      # Styling and responsive design
├── script.js       # Interactive features and animations
└── README.md       # This file
```

## How to Use

1. **Open in Browser**: Simply open `index.html` in any web browser
2. **Edit Content**: Open files in your code editor and customize:
   - Update your name and title in the hero section
   - Replace placeholder text with your bio
   - Update skill categories and items
   - Add your actual contact links (email, GitHub, LinkedIn, etc.)
   - Add your profile photo to replace the image placeholder

3. **Customize Colors**: In `styles.css`, look for the gradient colors:
   - Primary gradient: `#667eea` and `#764ba2`
   - Modify these hex values to match your brand

4. **Add Your Photo**: Replace the `.image-placeholder` div in `index.html` with:
   ```html
   <img src="your-photo.jpg" alt="Profile Photo" class="profile-image">
   ```

## Customization Tips

### Change Color Scheme
In `styles.css`, update these gradient colors:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Update Text
- Hero section: Change "Hi, I'm Samuel 👋" and subtitle
- About section: Add your biographical information
- Skills section: Update skill categories and items
- Contact section: Add your real contact information

### Add Your Photo
Replace the image placeholder with your actual photo file.

### Add More Sections
Duplicate any section and customize as needed. Don't forget to:
1. Add a new `<section>` in HTML
2. Add navigation link in the navbar
3. Add corresponding CSS styling

## Browser Compatibility

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers

## Deployment

This static site can be deployed to:
- **GitHub Pages** - Free hosting
- **Netlify** - Easy drag-and-drop deployment
- **Vercel** - Zero-config deployment
- **Any static hosting service** (AWS S3, Cloudflare Pages, etc.)

## Next Steps

1. Personalize all content with your information
2. Add your profile photo
3. Update social media links
4. Test on different devices
5. Deploy to your hosting platform

---

**Happy building! 🚀**
