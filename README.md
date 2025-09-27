# GTA VI Landing Page Scroll Animation

A modern, immersive web application featuring advanced scroll-triggered animations inspired by GTA VI. This project demonstrates sophisticated scroll-based animations using GSAP, SVG masking, and smooth scrolling techniques.

## 🎯 Features

- **Scroll-triggered animations** with GSAP ScrollTrigger
- **Smooth scrolling** powered by Lenis
- **SVG mask reveal effects** for logo animation
- **Layered image composition** with multiple visual elements
- **Responsive design** with mobile optimization
- **Gradient text effects** and cinematic transitions
- **Performance-optimized** animations

## 🛠️ Tech Stack

- **Vite** - Modern build tool and development server
- **GSAP** - High-performance animation library
- **Lenis** - Smooth scrolling library
- **Vanilla JavaScript** - No framework dependencies
- **CSS3** - Modern styling with custom properties
- **SVG** - Vector graphics for masking effects

## 📦 Dependencies

```json
{
  "gsap": "^3.13.0",
  "lenis": "^1.3.1",
  "vite": "^6.3.5"
}
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-40
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Build for production**
   ```bash
   npm run build
   ```

## 📁 Project Structure

```
component-40/
├── index.html              # Main HTML file
├── script.js              # Main JavaScript logic
├── logo.js                # Logo SVG data
├── styles.css             # Global styles
├── vite.config.js         # Vite configuration
├── package.json           # Project dependencies
├── public/                # Static assets
│   ├── hero-img-layer-1.jpg
│   ├── hero-img-layer-2.png
│   └── logo.png
└── README.md              # This file
```

## 🎨 Animation Details

### Scroll Triggers
- **0-15%**: Logo and copy fade out
- **0-85%**: Hero image scales from 1.5x to 1x
- **25-65%**: Fade overlay appears
- **70-85%**: Text reveal with gradient effect

### Key Components
- **Hero Section**: Multi-layered background with logo overlay
- **SVG Mask**: Custom path animation for logo reveal
- **Overlay System**: Fixed positioning with transform animations
- **Text Effects**: Gradient background clipping for text

## 🎯 Usage

1. **Scroll down** to trigger the animation sequence
2. **Watch the logo** reveal through the SVG mask effect
3. **Experience smooth transitions** between different scroll states
4. **View the final text** with gradient effects

## 📱 Responsive Design

The application includes mobile-optimized breakpoints:
- **Desktop**: Full-size animations and typography
- **Mobile** (max-width: 900px): Scaled down text and adjusted layouts

## ⚙️ Configuration

### Vite Configuration
The project uses Vite with custom asset handling for images:
- Supports JPEG, JPG, PNG, SVG, and GIF files
- Optimized asset naming and bundling
- Public directory copying enabled

### GSAP Configuration
- ScrollTrigger plugin registered
- Lenis integration for smooth scrolling
- Performance optimizations with `force3D` and `will-change`

## 🎨 Customization

### Colors
- Primary background: `#111117`
- Text color: `#fff`
- Gradient colors: `#e66461`

### Typography
- Font family: DM Sans
- Responsive font sizes
- Custom letter spacing and line heights

### Animation Timing
- Scroll duration: 5x viewport height
- Smooth transitions with GSAP easing
- Custom progress calculations for different effects

## 🚀 Performance

- **Hardware acceleration** with `force3D` transforms
- **Optimized animations** using GSAP's high-performance engine
- **Smooth scrolling** with Lenis RAF integration
- **Responsive images** with proper object-fit properties

## 📄 License

ISC License - See package.json for details

## 👨‍💻 Author

Codegrid - Animation Experiment 452

## 🤝 Contributing

This is a demonstration project showcasing advanced scroll animation techniques. Feel free to use as a reference for your own projects.

---

**Note**: This project is designed as an educational example of modern web animation techniques using GSAP and scroll-based interactions.
