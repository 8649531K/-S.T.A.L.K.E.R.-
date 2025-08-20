# S.T.A.L.K.E.R. Zone Website

## Overview

This is a static website project themed around the S.T.A.L.K.E.R. video game universe, featuring a dark, post-apocalyptic aesthetic with radiation-inspired visual effects. The site serves as an informational portal about "The Zone" - the fictional Chernobyl Exclusion Zone from the game series. It includes sections for zone information, factions, artifacts, and a contact form for users to "join" as stalkers.

The website emphasizes atmospheric design with glitch effects, scanlines, grain overlays, and a radiation-green color scheme to create an immersive cyberpunk/post-apocalyptic experience.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack**: Pure HTML5, CSS3, and vanilla JavaScript with no framework dependencies.

**Design Pattern**: Multi-page static website with shared navigation and consistent theming across all pages.

**Page Structure**:
- `index.html` - Homepage with hero section and zone introduction
- `about.html` - Information about The Zone
- `factions.html` - Details about different stalker factions
- `artifacts.html` - Catalog of zone artifacts
- `contact.html` - Contact/registration form

**Styling Architecture**:
- `main.css` - Core styles, CSS custom properties, base typography
- `animations.css` - Special effects (glitch, pulse, transitions)
- `responsive.css` - Mobile-first responsive design rules

The CSS uses a custom property system for consistent theming with radiation-green accent colors, dark backgrounds, and post-apocalyptic styling.

**JavaScript Architecture**: Single `main.js` file with modular function initialization pattern. Functions are organized by feature (navigation, animations, form handling, etc.) and initialized on DOM content loaded.

### Visual Effects System

**Atmospheric Effects**: The site uses multiple overlay layers for visual atmosphere:
- Grain overlay for film-like texture
- Scanlines for CRT monitor effect
- Glitch text animations
- Pulse effects for interactive elements

**Typography**: Uses Google Fonts (Orbitron and Share Tech Mono) for a futuristic, monospace aesthetic.

### Navigation System

**Responsive Design**: Mobile-first approach with hamburger menu for smaller screens. Navigation transforms from horizontal layout to full-screen overlay on mobile devices.

**State Management**: Active page highlighting and mobile menu state handled through CSS classes toggled by JavaScript.

### Form Handling

The contact form is designed for user registration but currently lacks backend integration. Form validation and submission would need backend services to be functional.

## External Dependencies

### Content Delivery Networks
- **Google Fonts**: Orbitron and Share Tech Mono font families for typography
- **Font Awesome**: Icons and symbols (version 6.0.0)

### Assets
- **Local SVG Icons**: Radiation symbol used in site branding
- **Image Assets**: Referenced in HTML but files not present in current repository

### Third-Party Services
Currently no backend services, databases, or API integrations. The project is purely client-side static content.

**Missing Integration Points**:
- Contact form submission (needs backend service)
- User registration system (needs database and authentication)
- Content management (currently hardcoded HTML)

The architecture is prepared for future backend integration, particularly for the contact form functionality and potential user management features.