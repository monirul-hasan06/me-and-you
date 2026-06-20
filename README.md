# Me & You - Special Moments Gallery

A beautiful, modern, and responsive photo gallery showcasing special moments between two people.

## ✨ Features

- **Modern Design**: Glassmorphism card effects with smooth animations
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Interactive Elements**: Hover effects and smooth transitions
- **Accessibility**: WCAG compliant with focus states and reduced motion support
- **Performance**: Lazy loading images and optimized CSS
- **Google Fonts**: Beautiful typography with Poppins font family
- **CSS Variables**: Easy theming and customization
- **Semantic HTML**: Proper structure for SEO and accessibility

## 📁 Project Structure

```
/workspace/
├── index.html              # Main HTML file
├── st.css/
│   └── style.css          # Modern CSS styles
├── images/
│   ├── Screenshot 2026-02-12 022257.png
│   ├── pokie2.jpg
│   ├── FB_IMG_me.jpg
│   └── pokie.jpg
└── README.md              # This file
```

## 🚀 Quick Start

### Option 1: Open Directly
Simply open `index.html` in your web browser.

### Option 2: Use a Local Server (Recommended)
```bash
# Using Python 3
python3 -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (if http-server is installed)
npx http-server
```

Then navigate to `http://localhost:8000` in your browser.

## 🎨 Customization

### Change Colors
Edit the CSS variables in `st.css/style.css`:

```css
:root {
    --primary-color: #e74c3c;      /* Main gradient color */
    --secondary-color: #c0392b;    /* Secondary gradient color */
    --text-light: #ecf0f1;         /* Light text color */
    --text-muted: #bdc3c7;         /* Muted text color */
}
```

### Update Links
Modify the Facebook profile links in `index.html`:
- Line 23: "Me" profile link
- Line 36: "You" profile link

### Add More Photos
Copy the existing `<article class="card">` structure and update the image source and details.

## 🛠 Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern features including:
  - CSS Variables
  - Flexbox
  - Backdrop filters
  - Animations
  - Media queries
- **JavaScript**: Minimal vanilla JS for interactions
- **Google Fonts**: Poppins typeface

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## ♿ Accessibility Features

- Keyboard navigation support
- Focus visible indicators
- Reduced motion preference support
- Semantic HTML structure
- Alt text for images
- ARIA-friendly markup

## 📄 License

This project is open source and available under the MIT License.

---

**Made with ❤️ for creating beautiful memories**
