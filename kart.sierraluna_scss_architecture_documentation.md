# KART.SIERRALUNA – SCSS ARCHITECTURE DOCUMENT

This document outlines the modular SCSS structure used for the elite racing & engineering platform.

## 1. `_variables.scss`
Defining the core technical palette and typography stack.

```scss
// Colors
$bg: #121212;            // Deep Charcoal
$gold: #F0D080;          // Muted Gold
$electric-blue: #00E5FF; // Telemetry Cyan
$white-broken: #F5F5F5;
$line: rgba(255, 255, 255, 0.1);
$glass: rgba(255, 255, 255, 0.03);

// Typography
$title-font: 'Cinzel Decorative', serif;
$ui-font: 'Cinzel', serif;
$body-font: 'EB Garamond', serif;
$tech-font: 'Space Mono', monospace;

// Layers
$z-nav: 1000;
$z-panel: 1100;
```

## 2. `_mixins.scss`
Reusable logic for the Techno-Mystic aesthetic.

```scss
@mixin glassmorphism($blur: 20px, $opacity: 0.03) {
  background: rgba(255, 255, 255, $opacity);
  backdrop-filter: blur($blur);
  -webkit-backdrop-filter: blur($blur);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

@mixin neon-glow($color) {
  text-shadow: 0 0 5px $color, 0 0 10px $color, 0 0 20px rgba($color, 0.5);
}

@mixin responsive-mq($breakpoint) {
  @if $breakpoint == mobile {
    @media (max-width: 768px) { @content; }
  } @else if $breakpoint == desktop {
    @media (min-width: 769px) { @content; }
  }
}
```

## 3. `_layout.scss` (Bento & Nav)
The structural bones of the SPA.

```scss
.nav-sticky {
  position: sticky;
  top: 0;
  width: 100%;
  z-index: $z-nav;
  @include glassmorphism(25px, 0.05);
}

.bento-grid {
  display: grid;
  gap: 1.5rem;
  padding: 2rem;
  
  @include responsive-mq(mobile) {
    grid-template-columns: 1fr;
  }
  
  @include responsive-mq(desktop) {
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  }
}

.identity-panel {
  position: fixed;
  right: -100%;
  width: 400px;
  height: 100vh;
  transition: right 0.6s cubic-bezier(0.23, 1, 0.32, 1);
  @include glassmorphism(40px, 0.08);
  
  &.active {
    right: 0;
  }
}
```

## 4. `_animations.scss`
Keyframes for the "Celestial Mechanic" experience.

```scss
@keyframes star-twinkle {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 1; }
}

@keyframes spinning-rings {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-entrance {
  animation: fade-in-up 0.8s ease forwards;
  @for $i from 1 through 10 {
    &:nth-child(#{$i}) {
      animation-delay: #{$i * 0.1}s;
    }
  }
}
```

## 5. `_components.scss`
Specific UI elements for Racing & Engineering.

```scss
.btn-start-engine {
  background: $gold;
  color: $bg;
  font-family: $tech-font;
  padding: 1rem 2rem;
  transition: all 0.3s ease;
  
  &:hover {
    box-shadow: 0 0 15px $gold;
    transform: scale(1.05);
  }
}

.scroll-progress {
  position: fixed;
  top: 0;
  left: 0;
  height: 3px;
  background: linear-gradient(to right, $gold, $electric-blue);
  z-index: $z-nav + 1;
}
```