# Obsidian Table — Angular

Dark moody food & drink landing page built with Angular 17 (standalone components).

## Project Structure

```
src/
├── app/
│   ├── app.component.ts          # Root component (cursor + reveal observer)
│   └── components/
│       ├── nav/                  # Sticky nav with scroll detection
│       ├── hero/                 # Animated hero section
│       ├── about/                # About / philosophy section
│       ├── menu/                 # Menu grid with *ngFor
│       ├── drinks/               # Cocktail list
│       ├── reservation/          # Form with ngModel two-way binding
│       └── footer/               # Footer
├── styles.css                    # Global CSS variables + reveal animations
├── main.ts                       # Bootstrap
└── index.html
```

## Getting Started

```bash
# Install dependencies
npm install

# Start dev server
npm start
# → http://localhost:4200

# Build for production
npm run build
```

## Key Angular Patterns Used

- **Standalone components** (Angular 17, no NgModule)
- **`*ngFor`** for menu items and drinks (data-driven)
- **`[(ngModel)]`** two-way binding on reservation form
- **`@HostListener`** for scroll and mouse events
- **`[class.scrolled]`** for conditional class binding
- **`(ngSubmit)`** for form submission handling
- **IntersectionObserver** for scroll-reveal animations
- **`requestAnimationFrame`** loop for smooth cursor lag effect
