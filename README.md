# 🤖 Robotics Evolution

A cinematic journey through the history and future of robotics, exploring synthetic intelligence and mechanical transcendence.

## Overview

**Robotics Evolution** is an immersive, visually stunning web experience that chronicles the evolution of robotics technology. This modern web application combines cutting-edge animations, sci-fi aesthetics, and smooth scroll-based interactions to create a captivating narrative about how far robotics has come and where it's heading.

## Features

✨ **Cinematic Animations**
- Smooth scroll-based parallax effects and transitions
- Spring physics for natural motion
- Staggered entrance animations

🎮 **Interactive UI**
- Custom cursor system with hover effects
- Real-time telemetry overlay displaying system diagnostics
- HUD elements with sci-fi aesthetics (scanning effects, crosshairs, REC indicators)

📹 **Rich Media**
- Optimized video playback with automatic play/pause based on scroll position
- Grayscale images with color restoration on hover
- Responsive media handling for mobile and desktop

🎨 **Modern Design**
- Dark theme with red accent colors for maximum visual impact
- Grid backgrounds and noise overlays
- Scanline effects and cinematic lighting
- Fully responsive design

⚡ **Performance**
- Mobile-optimized video formats
- Lazy loading and viewport-based rendering
- Smooth 60fps animations

## Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) - React 19
- **Language**: TypeScript 5.9
- **Styling**: Tailwind CSS 4 with PostCSS
- **Animations**: [Framer Motion](https://www.framer.com/motion/) (Motion library)
- **Icons**: [Lucide React](https://lucide.dev/)
- **AI Integration**: [Google GenAI](https://www.npmjs.com/package/@google/genai)
- **Build Tools**: ESLint, Autoprefixer

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Ademileke12/robo.git
   cd robo
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   - Navigate to [http://localhost:3000](http://localhost:3000)

## Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm start` - Run production build
- `npm run lint` - Run ESLint checks
- `npm run clean` - Clean build artifacts

## Project Structure

```
├── app/                          # Next.js app directory
│   ├── layout.tsx               # Root layout with metadata
│   ├── page.tsx                 # Home page
│   ├── globals.css              # Global styles
│   ├── error.tsx                # Error boundary
│   └── not-found.tsx            # 404 page
├── components/
│   └── RoboticsEvolution.tsx    # Main cinematic component
├── hooks/
│   └── use-mobile.ts            # Mobile detection hook
├── lib/
│   └── utils.ts                 # Utility functions
├── public/                       # Static assets
│   ├── arm.mp4                  # Robot arm video
│   └── arm-optimized.mp4        # Optimized video
├── package.json                 # Dependencies and scripts
├── tsconfig.json                # TypeScript configuration
├── next.config.ts               # Next.js configuration
└── README.md                    # This file
```

## Key Components

### RoboticsEvolution.tsx
The main component orchestrating the entire experience:

- **CustomCursor** - Follows mouse with spring physics, scales on interactive elements
- **TelemetryOverlay** - Displays real-time system diagnostics (latitude, longitude, velocity, temperature)
- **CinematicMedia** - Renders images and videos with HUD effects, scanlines, and color transitions
- **Hero Section** - Eye-catching title animation with cinematic text reveals

### Interactive Elements

- **Progress Bar** - Red animated bar at top indicating scroll progress
- **HUD Elements** - Recording indicator, system operation number, crosshairs
- **Hover Effects** - Color restoration from grayscale, custom cursor expansion
- **Responsive** - Automatically adapts layout for mobile, hiding animations on small screens

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers with CSS Grid support

## Performance Optimization

- Videos are mobile-detected and skipped on small screens
- Images lazy-load when entering viewport
- Animations use GPU acceleration
- Production build with optimized bundle size

## Configuration

### Environment Variables
Create a `.env.example` file for any API keys needed (Google GenAI):

```bash
cp .env.example .env.local
# Add your Google GenAI API key if using AI features
```

### Customization

- **Colors**: Modify Tailwind colors in `tailwind.config.ts`
- **Animations**: Adjust spring physics and duration in `RoboticsEvolution.tsx`
- **Content**: Update text, video sources, and images in the component
- **Typography**: Customize fonts in `globals.css`

## Deployment

### Deploy to Vercel (Recommended)
```bash
# Vercel CLI
vercel

# Or push to GitHub and connect Vercel dashboard
git push origin main
```

### Deploy to Other Platforms
```bash
npm run build
npm start
```

The app is production-ready and can be deployed to any Node.js hosting provider.

## Future Enhancements

- 🎬 Additional cinematic sections exploring robotics history
- 🤖 Interactive 3D robot models
- 📊 Real-time data visualizations
- 💬 AI-powered narrative generation
- 🎯 Scroll-triggered section animations
- 🌐 Multi-language support

## License

MIT License - Feel free to use this project for personal or commercial purposes.

## Author

[Ademileke](https://github.com/Ademileke12)

---

**Experience the future. Witness the evolution.** 🚀
