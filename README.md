# Goa Page

> A clean and responsive static website showcasing the beauty and culture of Goa

## Overview

Goa Page is a modern, lightweight static website built with pure HTML5 and CSS3. The project provides an elegant and informative presentation about Goa, featuring responsive design and optimized performance for all devices.

## Features

-  **Responsive Design** - Seamlessly adapts to all screen sizes (mobile, tablet, desktop)
-  **Modern UI** - Clean and intuitive user interface with carefully chosen color schemes
-  **High Performance** - Lightweight static site with minimal load times
-  **Cross-browser Compatible** - Works reliably across all modern browsers
-  **Accessible** - Built with accessibility best practices in mind
-  **Mobile-First** - Optimized for mobile devices first, then scaled up

## Project Structure

```
goa-page/
├── index.html          # Main HTML file
├── styles.css          # Stylesheet
├── README.md           # Documentation
└── assets/             # (Optional) Images and media files
```

## Quick Start

### Prerequisites

No build tools or dependencies required! You only need:
- A modern web browser
- A text editor (optional, for modifications)
- A local server (for testing, optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Anandu-12233/goa-page.git
   cd goa-page
   ```

2. **Open in browser**
   Simply double-click `index.html` or open it with your preferred browser:
   ```bash
   open index.html  # macOS
   start index.html  # Windows
   xdg-open index.html  # Linux
   ```

3. **Local server (optional)**
   For a proper local development experience with live reload:
   ```bash
   # Using Python 3
   python -m http.server 8000

   # Using Node.js
   npx http-server

   # Using PHP
   php -S localhost:8000
   ```

   Then open `http://localhost:8000` in your browser.

## Usage

The website is fully functional out of the box. To customize:

1. **Edit HTML content** - Modify `index.html` to change text, structure, and content
2. **Customize styles** - Update `styles.css` to adjust colors, fonts, and layouts
3. **Add images** - Place image files in an `assets/` folder and reference them in HTML
4. **Test responsiveness** - Use browser DevTools (F12) to test on different screen sizes

## Browser Support

| Browser | Support | Version |
|---------|---------|---------|
| Chrome | ✅ | Latest |
| Firefox | ✅ | Latest |
| Safari | ✅ | Latest |
| Edge | ✅ | Latest |
| IE 11 | ⚠️ | Limited |

## Performance

- **Page Size**: < 50KB (optimized)
- **Load Time**: < 1s on standard connections
- **Lighthouse Score**: 90+ (Performance, Accessibility, Best Practices)

## Contributing

Contributions are welcome! If you'd like to improve this project:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Make** your changes
4. **Commit** with clear messages (`git commit -m 'Add amazing feature'`)
5. **Push** to your branch (`git push origin feature/amazing-feature`)
6. **Open** a Pull Request

Please ensure your contributions follow these guidelines:
- Maintain code readability and consistency
- Test responsiveness on multiple devices
- Keep the codebase lightweight
- Add meaningful comments for complex sections
- Update documentation as needed

## Development

### Coding Standards

- Use semantic HTML5 elements
- Follow CSS naming conventions (BEM optional)
- Keep styles organized and maintainable
- Minimize use of inline styles
- Use relative units (em, rem) for scalability

### Tips for Maintenance

- Validate HTML with [W3C Validator](https://validator.w3.org/)
- Check CSS compatibility with [Can I Use](https://caniuse.com/)
- Test with browser DevTools
- Monitor performance with [Google Lighthouse](https://developers.google.com/web/tools/lighthouse)

## Deployment

### Option 1: GitHub Pages

1. Go to repository Settings > Pages
2. Set source to `main` branch
3. Your site will be live at `https://Anandu-12233.github.io/goa-page/`

### Option 2: Netlify

1. Connect your GitHub repository
2. Set build command: (leave empty for static sites)
3. Set publish directory: `./`
4. Deploy!

### Option 3: Vercel

1. Import project from GitHub
2. No configuration needed
3. Automatic deployments on every push

### Option 4: Traditional Hosting

1. Upload files via FTP/SSH to your web server
2. Ensure `index.html` is in the root directory
3. Access your domain

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

The MIT License allows you to:
- ✅ Use commercially
- ✅ Modify the source code
- ✅ Distribute copies
- ✅ Include in proprietary software

The only requirement is to include a license notice.

## Changelog

### Version 1.0.0
- Initial release
- Responsive design implementation
- Core feature set

## Roadmap

- [ ] Add dark mode toggle
- [ ] Implement lazy loading for images
- [ ] Add animations and transitions
- [ ] Create blog section
- [ ] Add contact form
- [ ] Implement SEO optimizations

## Troubleshooting

### Website not displaying correctly
- Clear browser cache (Ctrl+Shift+Delete or Cmd+Shift+Delete)
- Check browser console for errors (F12)
- Ensure all files are in the correct directory

### Styles not loading
- Verify `styles.css` is in the same directory as `index.html`
- Check the path in the `<link>` tag in HTML
- Ensure CSS file is not blocked by browser security policies

### Images not showing
- Verify image paths are relative or absolute URLs
- Check image file formats are supported (JPEG, PNG, GIF, WebP)
- Use DevTools to check for 404 errors

## Resources & References

- [MDN Web Docs](https://developer.mozilla.org/) - HTML/CSS documentation
- [Can I Use](https://caniuse.com/) - Browser compatibility checker
- [Google Fonts](https://fonts.google.com/) - Free typography
- [ColorHunt](https://colorhunt.co/) - Color palette inspiration

## Contact & Support

- **Author**: [Anandu-12233](https://github.com/Anandu-12233)
- **Issues**: [GitHub Issues](https://github.com/Anandu-12233/goa-page/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Anandu-12233/goa-page/discussions)

## Acknowledgments

- Thanks to all contributors
- Inspired by modern web design practices
- Built with passion for clean, accessible code

---

<div align="center">

**[⬆ back to top](#goa-page)**

Made with by [Anandu-12233](https://github.com/Anandu-12233)

</div>
