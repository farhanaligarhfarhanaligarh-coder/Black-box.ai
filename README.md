# Hair Salmon Website

A beautiful, responsive website dedicated to the magnificent Hair Salmon - nature's most remarkable aquatic marvel.

## Features

- **Responsive Design**: Fully optimized for desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, elegant design with smooth animations and transitions
- **Interactive Elements**: Dynamic navigation, parallax effects, and animated sections
- **Gallery**: Beautiful showcase of Hair Salmon imagery with lightbox functionality
- **Contact Form**: Functional contact form with validation
- **Conservation Information**: Educational content about Hair Salmon preservation

## Technologies Used

- **HTML5**: Semantic markup for better accessibility and SEO
- **CSS3**: Modern styling with CSS Grid, Flexbox, and custom animations
- **JavaScript**: Vanilla JS for interactivity and dynamic features
- **Google Fonts**: Playfair Display and Poppins font families

## File Structure

```
/
├── index.html          # Main HTML file
├── styles.css          # All CSS styling and responsive design
├── script.js           # JavaScript for interactivity
├── assets/             # Assets directory
│   └── images/         # Images directory (add your images here)
└── README.md           # This file
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, or Edge)
- A local web server (optional, but recommended)

### Installation & Usage

1. **Clone or download this repository**

2. **Open the website**:

   **Option A: Direct File Access**
   - Simply open `index.html` in your web browser

   **Option B: Using Python's built-in server**
   ```bash
   # Python 3
   python -m http.server 8000
   ```
   Then navigate to `http://localhost:8000`

   **Option C: Using Node.js http-server**
   ```bash
   # Install http-server globally (one time)
   npm install -g http-server

   # Run the server
   http-server
   ```
   Then navigate to `http://localhost:8080`

3. **Customize the content**:
   - Edit `index.html` to update text content
   - Modify `styles.css` to change colors, fonts, or layout
   - Update `script.js` to add or modify interactive features

## Customization Guide

### Colors

The website uses CSS variables for easy color customization. Edit these in `styles.css`:

```css
:root {
    --primary-color: #FF8A65;      /* Main accent color */
    --secondary-color: #4A90E2;    /* Secondary accent */
    --accent-color: #FFD700;       /* Gold accent */
    --text-dark: #2C3E50;          /* Dark text */
    --text-light: #FFFFFF;         /* Light text */
    --bg-light: #F8F9FA;           /* Light background */
}
```

### Adding Real Images

1. Add your images to the `assets/images/` directory
2. Update the HTML to reference your images:
   ```html
   <img src="assets/images/your-image.jpg" alt="Description">
   ```
3. Update CSS background images if needed

### Sections

The website includes these main sections:
- **Hero**: Eye-catching landing section
- **About**: Information about Hair Salmon
- **Features**: Key characteristics
- **Gallery**: Visual showcase
- **Conservation**: Preservation efforts
- **Contact**: Contact form

## Features Breakdown

### Navigation
- Sticky navigation bar with smooth scroll
- Mobile-responsive hamburger menu
- Auto-hiding on scroll down, appearing on scroll up
- Active section highlighting

### Animations
- Fade-in animations on scroll
- Parallax effect on hero section
- Hover effects on cards and images
- Smooth transitions throughout

### Form Validation
- Client-side validation for contact form
- Email format checking
- Success/error message display

### Responsive Breakpoints
- Desktop: 1200px and above
- Tablet: 768px - 1199px
- Mobile: Below 768px

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## Performance

The website is optimized for performance:
- No external dependencies (except Google Fonts)
- Lightweight vanilla JavaScript
- Optimized CSS with minimal overhead
- SVG graphics for scalability

## Accessibility

- Semantic HTML5 elements
- ARIA labels for interactive elements
- Keyboard navigation support
- Sufficient color contrast ratios

## Future Enhancements

Consider adding:
- Blog section for Hair Salmon news and updates
- Video content integration
- Interactive map of Hair Salmon habitats
- Newsletter subscription
- Social media feed integration
- Backend integration for contact form
- Multi-language support

## Contributing

Feel free to fork this project and customize it for your needs!

## License

This project is open source and available for personal and commercial use.

## Credits

- Design and Development: Created with HTML, CSS, and JavaScript
- Fonts: Google Fonts (Playfair Display & Poppins)
- Icons: Custom SVG graphics

## Contact

For questions or feedback about this website, please use the contact form on the site.

---

**Enjoy exploring the magnificent world of Hair Salmon!**
