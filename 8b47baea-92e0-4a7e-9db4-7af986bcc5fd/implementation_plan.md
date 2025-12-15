# IGLO Studio Marketing Site - Implementation Plan

A sophisticated single-page marketing site featuring full-viewport 3D scenes, smooth scroll-driven transitions, and mouse parallax interactions inspired by igloo.inc's aesthetic.

## User Review Required

> [!IMPORTANT]
> **Project Name & Branding**: Using "IGLO STUDIO" as the fictional studio name to avoid trademark conflicts with Igloo Inc. All content, copy, and project names will be original.

> [!IMPORTANT]
> **Performance Considerations**: The site will be GPU-intensive with WebGL rendering and post-processing effects. Fallbacks will be provided for low-end devices and non-WebGL browsers.

## Proposed Changes

### Project Structure

#### [NEW] [Project Root](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio)

```
iglo-studio/
├── public/
│   └── audio/
│       └── ambient.mp3 (placeholder)
├── src/
│   ├── components/
│   │   ├── Navigation.js
│   │   ├── ProjectCarousel.js
│   │   └── SoundToggle.js
│   ├── scenes/
│   │   ├── SceneManager.js
│   │   ├── IglooGeometry.js
│   │   └── PostProcessing.js
│   ├── styles/
│   │   ├── main.scss
│   │   ├── _variables.scss
│   │   ├── _typography.scss
│   │   └── _components.scss
│   ├── utils/
│   │   ├── scrollController.js
│   │   └── mouseParallax.js
│   ├── main.js
│   └── data.js (project data)
├── index.html
├── package.json
└── vite.config.js
```

---

### Core Three.js Scene

#### [NEW] [SceneManager.js](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/scenes/SceneManager.js)

**Purpose**: Centralized manager for the Three.js scene, handling initialization, rendering, and state transitions.

**Key Features**:
- WebGL renderer with adaptive pixel ratio (clamped for performance)
- Perspective camera with smooth transitions
- Soft lighting setup (ambient + directional lights)
- Post-processing pipeline (EffectComposer with chromatic aberration, bloom, film grain)
- Public API methods:
  - `setProject(id)` - Updates scene for different projects
  - `setSection(sectionName)` - Animates camera for section transitions
  - `setTheme(themeConfig)` - Adjusts materials and accent colors
  - `updateMouseParallax(x, y)` - Smooth camera parallax based on cursor

#### [NEW] [IglooGeometry.js](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/scenes/IglooGeometry.js)

**Purpose**: Creates the abstract "igloo-like" central 3D object using low-poly geometry.

**Implementation**:
- Custom geometry combining icosahedrons, toruses, and subtle displacement
- MeshStandardMaterial with subtle metalness and roughness
- Responsive to project state (morphs geometry, changes colors)
- Ambient idle animation (slow rotation, floating)

#### [NEW] [PostProcessing.js](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/scenes/PostProcessing.js)

**Purpose**: Configures post-processing effects for visual polish.

**Effects Stack**:
- Chromatic aberration (subtle RGB split on edges)
- UnrealBloomPass (soft glow on bright elements)
- Film grain/noise overlay
- Vignette (optional, very subtle)

---

### Layout Components

#### [NEW] [Navigation.js](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/components/Navigation.js)

**Purpose**: Fixed navigation header with smooth interactions.

**Structure**:
- Top-left: "IGLO STUDIO" wordmark logo
- Top-right: Nav items ("Studio", "Ventures", "Contact")
- Hover states: opacity fade + subtle letter-spacing increase
- Responsive: Hamburger menu on mobile

#### [NEW] [ProjectCarousel.js](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/components/ProjectCarousel.js)

**Purpose**: Horizontal scroll-snapped project showcase.

**Features**:
- 4-6 project cards with minimal borders
- Each card shows: title, description, role tags
- Click/scroll interaction triggers:
  - SceneManager.setProject(id)
  - SceneManager.setTheme(projectTheme)
  - UI accent color transition
- Smooth scroll snap on desktop, swipe on mobile

#### [NEW] [SoundToggle.js](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/components/SoundToggle.js)

**Purpose**: Optional ambient sound control.

**Implementation**:
- Small toggle button (muted by default)
- Loads ambient audio only when enabled
- Modular design - removable without breaking visuals

---

### Interaction Systems

#### [NEW] [scrollController.js](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/utils/scrollController.js)

**Purpose**: GSAP-powered scroll animations and section transitions.

**Behavior**:
- Detects scroll position and active section
- Triggers SceneManager section transitions
- Animates content fade-in/out
- Parallax background elements
- ScrollTrigger integration for pin/scrub effects

#### [NEW] [mouseParallax.js](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/utils/mouseParallax.js)

**Purpose**: Smooth, eased mouse-driven parallax on 3D camera.

**Implementation**:
- Tracks normalized mouse position (-1 to 1)
- GSAP easing (Expo.easeOut) for smooth camera movement
- Respects reduced motion preferences
- Disabled on mobile/touch devices

---

### Styling System

#### [NEW] [main.scss](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/styles/main.scss)

**Design Tokens**:
- **Colors**: 
  - Base: `#f8f8f8` (near-white), `#1a1a1a` (charcoal)
  - Accents: `#6dd5ed` (ice blue), `#a78bfa` (soft violet)
- **Typography**:
  - Display: "Space Grotesk" (wide, headings)
  - Body: "Inter" (body text)
  - Tight letter-spacing on headings (-0.02em)
- **Spacing**: 8px base scale
- **Transitions**: 0.3s ease-out defaults

#### [NEW] [_components.scss](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/styles/_components.scss)

**UI Components**:
- `.hero` - Full-viewport section with centered content
- `.project-card` - Minimal bordered cards with hover states
- `.section-content` - Two-column layouts for About section
- `.nav` - Fixed header styling
- All components use design tokens for consistency

---

### Content & Data

#### [NEW] [data.js](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/data.js)

**Purpose**: Centralized project and content data.

**Structure**:
```javascript
export const projects = [
  {
    id: 'chain-quest',
    title: 'ChainQuest',
    description: 'Gamified on-chain adventure platform',
    roles: ['Brand', 'Product'],
    theme: { accent: '#6dd5ed', materialColor: 0x6dd5ed }
  },
  // ... 5 more projects
];

export const content = {
  hero: {
    headline: 'Building playful experiences on-chain',
    subheadline: 'A creative crypto studio...'
  },
  about: {
    mission: 'We are a parent company...'
  }
};
```

**Editing**: All copy and project details are easily editable in this single file.

---

### Entry Point & HTML

#### [NEW] [main.js](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/src/main.js)

**Purpose**: Application entry point and orchestration.

**Responsibilities**:
- Initialize SceneManager
- Mount Navigation and ProjectCarousel components
- Set up scroll and mouse event listeners
- Initialize GSAP ScrollTrigger
- Handle resize and performance monitoring
- Provide WebGL fallback if unavailable

#### [NEW] [index.html](file:///C:/Users/acer/.gemini/antigravity/scratch/iglo-studio/index.html)

**Structure**:
- Semantic HTML5 with proper meta tags (SEO, viewport, description)
- Canvas element for Three.js scene
- Section containers: `#hero`, `#projects`, `#about`
- Minimal initial markup (hydrated by JS)
- Preload critical fonts

---

## Verification Plan

### Automated Tests

```bash
# Build production bundle
npm run build

# Preview production build
npm run preview

# Check bundle size
npm run build -- --mode=production
```

### Manual Verification

1. **Visual & Interaction Testing**:
   - Verify smooth 60fps scrolling and mouse parallax
   - Test project carousel interactions and 3D scene updates
   - Confirm hover states and micro-interactions
   - Check color theme transitions between projects

2. **Responsiveness**:
   - Test on desktop (1920px, 1440px, 1024px)
   - Test on tablet (768px) and mobile (375px, 320px)
   - Verify hamburger menu on narrow screens
   - Confirm simplified effects on mobile

3. **Performance**:
   - Monitor FPS in dev tools
   - Test on low-end device or throttled CPU
   - Verify WebGL fallback message appears when disabled
   - Check adaptive pixel ratio limits on high-DPI screens

4. **Accessibility**:
   - Keyboard navigation through nav items and project cards
   - Reduced motion preference respected
   - Semantic HTML structure
   - Proper ARIA labels on interactive elements

5. **Sound System** (optional):
   - Toggle ambient sound on/off
   - Verify muted by default
   - Confirm audio doesn't interfere with visuals
