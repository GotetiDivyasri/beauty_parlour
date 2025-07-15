# Bella Beauty Parlour Website

A beautiful, responsive CMS website for a beauty parlour built with Bootstrap 5 and modern web technologies.

## 🌟 Features

### 📱 Responsive Design
- Mobile-first approach with Bootstrap 5
- Fully responsive across all devices
- Modern, clean design with beautiful animations

### 🎨 Pages Included
- **Home** - Hero section, services preview, testimonials
- **Services** - Detailed service listings with pricing
- **Gallery** - Portfolio showcase with filtering
- **About** - Company story, team members, values
- **Contact** - Contact form, map, business hours
- **Booking** - Interactive appointment booking system

### ✨ Key Features
- **Interactive Booking System** - Complete appointment booking with time slots
- **Service Filtering** - Dynamic filtering in gallery and services
- **Contact Forms** - Functional contact and booking forms
- **Gallery Lightbox** - Image gallery with lightbox functionality
- **Smooth Animations** - CSS animations and transitions
- **Social Media Integration** - Social media links and sharing
- **SEO Optimized** - Proper meta tags and semantic HTML

### 🎯 Technical Features
- Bootstrap 5.3.0 framework
- Font Awesome 6.0.0 icons
- Custom CSS with CSS variables
- Vanilla JavaScript for interactivity
- Form validation and handling
- Cross-browser compatibility

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- A web server (optional, for local development)

### Installation

1. **Download the project files**
   ```bash
   git clone <repository-url>
   cd bella-beauty-website
   ```

2. **Open the website**
   - Simply open `index.html` in your web browser
   - Or serve it using a local web server

3. **For local development server:**
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```

## 📁 Project Structure

```
bella-beauty-website/
├── index.html              # Homepage
├── services.html           # Services page
├── gallery.html            # Gallery page
├── about.html              # About page
├── contact.html            # Contact page
├── booking.html            # Booking page
├── assets/
│   ├── css/
│   │   └── style.css       # Custom styles
│   ├── js/
│   │   └── script.js       # Interactive functionality
│   └── images/             # Image assets (placeholder)
├── README.md               # This file
└── .gitignore             # Git ignore file
```

## 🎨 Customization

### Colors
The website uses CSS custom properties for easy color customization:

```css
:root {
    --primary-color: #e91e63;      /* Pink primary color */
    --secondary-color: #f8bbd9;    /* Light pink secondary */
    --accent-color: #9c27b0;       /* Purple accent */
    --dark-color: #2c3e50;         /* Dark text color */
    --light-color: #f8f9fa;        /* Light background */
}
```

### Fonts
The website uses system fonts for optimal performance:
- Primary: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif

### Images
Replace placeholder images in the `assets/images/` directory with your own:
- Hero images (1200x800px recommended)
- Service images (600x400px recommended)
- Gallery images (400x300px recommended)
- Team photos (300x300px recommended)

## 🔧 Configuration

### Contact Information
Update contact details in all HTML files:
- Address: 123 Beauty Street, City, State 12345
- Phone: (555) 123-4567
- Email: info@bellabeauty.com

### Business Hours
Modify business hours in `contact.html`:
- Monday-Friday: 9:00 AM - 7:00 PM
- Saturday: 9:00 AM - 6:00 PM
- Sunday: Closed

### Services and Pricing
Update service information in `services.html` and `booking.html`:
- Service names and descriptions
- Pricing information
- Service duration
- Available specialists

## 💡 Usage Guide

### For Customers
1. **Browse Services** - View available services on the Services page
2. **Check Gallery** - See previous work in the Gallery
3. **Book Appointment** - Use the booking form to schedule services
4. **Contact** - Use the contact form for inquiries

### For Business Owners
1. **Update Content** - Modify HTML files to update business information
2. **Add Services** - Add new services to the services page
3. **Update Gallery** - Add new work to the gallery
4. **Manage Bookings** - Handle appointment requests (requires backend integration)

## 🌐 Browser Support

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+
- iOS Safari 12+
- Android Chrome 60+

## 📋 To-Do / Enhancement Ideas

### Backend Integration
- [ ] Connect forms to backend service
- [ ] Add appointment management system
- [ ] Implement user authentication
- [ ] Add payment processing

### Additional Features
- [ ] Online chat support
- [ ] Email newsletter signup
- [ ] Blog section
- [ ] Customer reviews system
- [ ] Loyalty program
- [ ] Multi-language support

### Performance Optimization
- [ ] Image optimization and lazy loading
- [ ] CSS and JS minification
- [ ] Service worker for offline functionality
- [ ] CDN integration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For support and questions:
- Email: developer@example.com
- Documentation: [Project Wiki](link-to-wiki)
- Issues: [GitHub Issues](link-to-issues)

## 🙏 Acknowledgments

- Bootstrap team for the excellent framework
- Font Awesome for beautiful icons
- Unsplash for placeholder images
- Google Fonts for typography options

---

**Built with ❤️ for the beauty industry**