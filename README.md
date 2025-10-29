# Modern Portfolio Website

A beautiful, single-page scrollable portfolio website inspired by Luma's modern design aesthetic.

## Features

- ✨ Modern, clean design with smooth animations
- 📱 Fully responsive layout
- 🎨 Gradient effects and floating card animations
- 🖱️ Interactive cursor follower
- 📧 Contact form with validation
- 🚀 Smooth scroll navigation
- ⚡ Optimized performance

## Sections

1. **Hero** - Eye-catching introduction with animated floating cards
2. **About** - Personal introduction and skills showcase
3. **Work** - Portfolio projects with descriptions and tech stacks
4. **Contact** - Contact form and information
5. **Footer** - Social links and copyright

## Technologies Used

- HTML5
- CSS3 (Custom Properties, Grid, Flexbox, Animations)
- Vanilla JavaScript (Intersection Observer, Smooth Scroll)

## Getting Started

Simply open `index.html` in your web browser to view the portfolio.

For local development, you can use any static file server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js http-server
npx http-server

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000` in your browser.

## Customization

### Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #ec4899;
    /* ... other variables */
}
```

### Content

Update the HTML content in `index.html` to match your personal information:

- Replace placeholder text with your own content
- Update contact information
- Add your actual projects
- Customize skills and expertise

### Projects

Add or modify projects in the Work section by copying the `.project-card` structure.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT License - feel free to use this template for your own portfolio!
