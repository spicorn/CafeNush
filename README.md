# Cafe Nush - Modern Coffee Website

A modern, award-winning website for Cafe Nush built with React.jsx and Tailwind CSS. This website features stunning animations, responsive design, and modern web technologies.

## Features

### 🎨 Modern Design
- Beautiful gradient backgrounds and modern color scheme
- Smooth animations and transitions using Framer Motion
- Responsive design that works on all devices
- Premium typography with Google Fonts (Playfair Display & Inter)

### ☕ Coffee Shop Features
- Interactive menu with cart functionality
- Photo gallery with lightbox modal
- Customer reviews carousel
- Location finder with Google Maps integration
- Contact form with validation
- Online ordering system

### 🚀 Technical Features
- Built with React 18 and Vite
- Tailwind CSS for styling
- Framer Motion for animations
- Intersection Observer for scroll animations
- Modern ES6+ JavaScript
- Mobile-first responsive design

## Getting Started

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository or navigate to the project directory
2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and visit `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Project Structure

```
src/
├── components/
│   ├── Header.jsx          # Navigation header
│   ├── Hero.jsx            # Hero section with animations
│   ├── About.jsx           # About section with stats
│   ├── Menu.jsx            # Interactive menu with cart
│   ├── Gallery.jsx         # Photo gallery with lightbox
│   ├── Reviews.jsx         # Customer reviews carousel
│   ├── Locations.jsx       # Location finder
│   ├── Contact.jsx         # Contact form
│   └── Footer.jsx          # Footer with links
├── App.jsx                 # Main app component
├── main.jsx               # React entry point
└── index.css              # Global styles and Tailwind imports
```

## Customization

### Colors
The color scheme can be customized in `tailwind.config.js`:
- `cafe-brown`: #8B4513
- `cafe-cream`: #F5F5DC
- `cafe-gold`: #DAA520
- `cafe-dark`: #2C1810

### Content
- Update menu items in `src/components/Menu.jsx`
- Modify contact information in `src/components/Contact.jsx`
- Change location details in `src/components/Locations.jsx`
- Update company information in `src/components/About.jsx`

## Technologies Used

- **React 18** - Modern React with hooks
- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **Lucide React** - Beautiful icons
- **React Intersection Observer** - Scroll animations

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is created for Cafe Nush. All rights reserved.

## Contact

For questions or support, please contact:
- Email: info@cafenush.co.zw
- Phone: +263 77 123 4567
- Website: https://www.cafenush.co.zw
