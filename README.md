# 🚗 Premium Car Detailing Website

A modern, responsive single-page website for a car detailing shop built with React, Vite, and Tailwind CSS.

![Car Detailing Website](https://images.unsplash.com/photo-1558618666-fcd25c85cd64?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1200&q=80)

## ✨ Features

### 🎯 Complete Website Sections
- **Hero Section** - Eye-catching banner with WhatsApp integration
- **About Us** - Professional introduction with statistics
- **Services** - 7 comprehensive car detailing services
- **Gallery** - Before/after photo showcase with modal viewing
- **Testimonials** - Customer reviews with ratings
- **Contact** - WhatsApp integration and contact form
- **Footer** - Quick links and social media integration

### 🚀 Technical Features
- **Responsive Design** - Mobile-first approach for all screen sizes
- **WhatsApp Integration** - Direct messaging to business number (7979761746)
- **Contact Form** - Sends structured messages via WhatsApp
- **Smooth Animations** - Hover effects and transitions
- **Professional UI** - Clean, modern design with soft colors
- **SEO Optimized** - Proper meta tags and structure

### 🛠️ Services Offered
- Interior Cleaning
- Foam Wash
- Ceramic Coating
- PPF (Paint Protection Film)
- Exterior Polishing
- Headlight Restoration
- Engine Bay Cleaning

## 🛠️ Tech Stack

- **Frontend**: React 19.1.1
- **Build Tool**: Vite 7.1.2
- **Styling**: Tailwind CSS 3.4.0
- **Icons**: Heroicons (SVG)
- **Fonts**: Inter (Google Fonts)
- **Images**: Unsplash (High-quality stock photos)

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/iamshivamjha/car-detailing-website.git
   cd car-detailing-website
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   ```
   http://localhost:5173
   ```

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## 📱 Responsive Design

The website is fully responsive and optimized for:
- 📱 Mobile phones (320px+)
- 📱 Tablets (768px+)
- 💻 Desktops (1024px+)
- 🖥️ Large screens (1280px+)

## 🎨 Design Features

- **Color Scheme**: Professional blue and gray palette
- **Typography**: Inter font family for clean readability
- **Layout**: Card-based design with shadows and hover effects
- **Images**: High-quality car detailing photos
- **Animations**: Smooth transitions and hover effects

## 📞 WhatsApp Integration

The website includes multiple WhatsApp integration points:
- Hero section CTA button
- Contact form submission
- Footer WhatsApp button
- All buttons configured for number: **7979761746**

## 🚀 Deployment

### Netlify (Recommended)

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy to Netlify**
   - Connect your GitHub repository to Netlify
   - Set build command: `npm run build`
   - Set publish directory: `dist`
   - Deploy!

### Vercel

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy**
   ```bash
   vercel --prod
   ```

## 📁 Project Structure

```
car-detailing-website/
├── public/
│   └── vite.svg
├── src/
│   ├── components/
│   │   ├── Hero.jsx
│   │   ├── About.jsx
│   │   ├── Services.jsx
│   │   ├── Gallery.jsx
│   │   ├── Testimonials.jsx
│   │   ├── Contact.jsx
│   │   └── Footer.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── netlify.toml
└── README.md
```

## 🎯 Key Components

### Hero Section
- Full-width background image
- Compelling headline and subheadline
- WhatsApp CTA button

### Services Section
- 7 service cards with icons and descriptions
- Hover effects and animations
- Professional images for each service

### Gallery Section
- Before/after car detailing photos
- Modal popup for detailed viewing
- Responsive grid layout

### Contact Section
- Contact form with WhatsApp integration
- Business information and hours
- Location placeholder for Google Maps

## 🔧 Customization

### Changing WhatsApp Number
Update the number in all components:
```javascript
const whatsappUrl = `https://wa.me/YOUR_NUMBER?text=${encodeURIComponent(message)}`;
```

### Updating Business Information
Modify the following files:
- `src/components/Contact.jsx` - Contact details
- `src/components/Footer.jsx` - Footer information
- `src/components/About.jsx` - About section content

### Adding Your Own Images
Replace Unsplash URLs with your own images:
- Update image URLs in all components
- Ensure images are optimized for web
- Maintain aspect ratios for consistency

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Shivam Prakash Jha**
- GitHub: [@iamshivamjha](https://github.com/iamshivamjha)
- LinkedIn: [shivam-prakash-jha-1a7b78156](https://linkedin.com/in/shivam-prakash-jha-1a7b78156)
- Currently: Intern at KPIT Technologies

## 🙏 Acknowledgments

- Images from [Unsplash](https://unsplash.com)
- Icons from [Heroicons](https://heroicons.com)
- Fonts from [Google Fonts](https://fonts.google.com)
- Built with [React](https://react.dev) and [Vite](https://vitejs.dev)

---

⭐ **Star this repository if you found it helpful!**

🚗 **Perfect for car detailing businesses, auto shops, and automotive service providers.**