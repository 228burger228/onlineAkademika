# Design System & Guidelines

## 🎨 Color Palette

### Primary
- **Orange-600**: #EA580C — главный акцент для CTA, hover-states
- **Orange-50**: #FFF7ED — фоновый акцент

### Neutral
- **Gray-900**: #111827 — основной текст (h1, h2, strong)
- **Gray-600**: #4B5563 — вторичный текст (body, descriptions)
- **Gray-400**: #9CA3AF — третичный текст (meta-info, disabled)
- **Gray-100**: #F3F4F6 — light background sections
- **White**: #FFFFFF — card backgrounds, main bg

### Status
- **Green**: #10B981 — success, positive results
- **Red**: #EF4444 — errors, warnings

## 📐 Typography

### Font Stack
```css
--font-display: 'Nunito', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
--font-body: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

### Sizes & Weights
- **H1**: Nunito 800, 56px/36px mobile, line-height 1.1
- **H2**: Nunito 700, 36px/28px mobile, line-height 1.2
- **H3**: Nunito 700, 24px/20px mobile, line-height 1.3
- **Body**: Inter 400, 16px, line-height 1.7
- **Small**: Inter 400, 14px, line-height 1.5
- **Tiny**: Inter 400, 12px/13px, line-height 1.4

### Line Heights
- Headings: 1.1–1.3 (tighter)
- Body text: 1.7–1.8 (readable)
- UI elements: 1.5 (compact)

## 🎯 Component System

### Buttons
```html
<!-- Primary: Main CTA -->
<a href="#" class="btn-primary">Action</a>

<!-- Secondary: Alternative action -->
<a href="#" class="btn-secondary">Learn More</a>

<!-- Sizes -->
<button class="px-6 py-3">Regular</button>
<button class="px-4 py-2 text-sm">Small</button>
```

### Cards
```html
<div class="card p-6">
    <!-- Content -->
</div>
```
Features:
- 1px border (#E5E7EB)
- 2px shadow on base
- Hover: shadow increases, translate(-2px)
- Border-radius: 12px (xl)

### Form Elements
- Input height: 44px (touch-friendly)
- Border: 1px #D1D5DB
- Focus: Orange border + light orange ring
- Padding: 12px 16px

### Spacing (Tailwind scale)
- 4px = gap-1
- 8px = gap-2
- 16px = gap-4
- 24px = gap-6
- 32px = gap-8

### Shadows
```css
--shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
--shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
--shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
```

## 📱 Responsive Design (Mobile-First)

### Breakpoints (Tailwind)
- **sm**: 640px — small tablets
- **md**: 768px — tablets
- **lg**: 1024px — desktops
- **xl**: 1280px — wide screens

### Layout Rules
1. **Mobile (< 640px)**:
   - Single column for grids
   - Full-width buttons
   - Smaller padding (1.5rem)
   - H1: 32px, H2: 24px

2. **Tablet (640px–1024px)**:
   - 2-column grid for cards
   - Adjusted font sizes
   - Medium padding (2rem)

3. **Desktop (> 1024px)**:
   - Full 3-column grids
   - Optimal spacing
   - Max-width: 1200px containers

## 🎬 Animations

### Transitions
- Default: `transition-all duration-300`
- Hover effects: Quick (300ms)
- Focus states: Subtle

### Effects
```css
/* Card hover */
hover:shadow-md hover:-translate-y-1

/* Button hover */
hover:bg-orange-700 hover:-translate-y-0.5 hover:shadow-lg

/* FAQ toggle */
group-open:rotate-45 transition-transform
```

### Motion
- No parallax on mobile (for accessibility)
- Smooth scroll behavior
- No auto-animations on load (accessibility)

## ♿ Accessibility

### WCAG 2.1 AA Compliance
- ✅ Color contrast ratio > 4.5:1 for text
- ✅ Focus states visible (:focus-ring)
- ✅ Semantic HTML (nav, section, footer)
- ✅ Form labels properly associated
- ✅ Alt text for images (when used)

### Keyboard Navigation
- Tab order: logical (left to right, top to bottom)
- Focus indicators: visible 2px outline
- Skip links: implement if many interactive elements

### Screen Readers
- Use semantic HTML structure
- ARIA labels for complex components
- Descriptive link text (not "click here")

## 🚀 Performance Targets

- **LCP** (Largest Contentful Paint): < 2.5s
- **CLS** (Cumulative Layout Shift): < 0.1
- **FID** (First Input Delay): < 100ms
- **TTL** (Time to Interactive): < 3.5s

### Optimization Tips
1. Inline critical CSS
2. Defer non-critical JS
3. Optimize images (lazy-load)
4. Use modern image formats (WebP)
5. Minimize blocking resources

## 📐 Grid System

```html
<!-- 3-column grid (responsive) -->
<div class="grid md:grid-cols-3 gap-6">
    <div class="card">...</div>
</div>

<!-- 2-column on tablet, 1 on mobile -->
<div class="grid md:grid-cols-2 gap-8">
    <div>...</div>
</div>
```

## 🎨 Dark Mode (Future)

Future dark mode should use:
- **Dark bg**: #0F172A (slate-950)
- **Dark text**: #F1F5F9 (slate-100)
- **Dark card**: #1E293B (slate-800)
- **Accent**: #FBBF24 (amber-400) for better contrast

## 📊 Layout Spacing Rhythm

```
Section padding: 5rem (mobile: 2.5rem)
Container max-width: 1200px
Gutters: 1.5rem (mobile: 1rem)
Card padding: 1.5rem–2rem
Gap between cards: 1.5rem–2rem
```

## 🔧 How to Extend

### Add New Card Variant
```html
<div class="card p-6 border-l-4 border-orange-600">
    <!-- Highlighted card with left border -->
</div>
```

### Add New Button Style
```html
<button class="px-4 py-2 bg-gray-100 text-gray-900 rounded-lg hover:bg-gray-200">
    Secondary
</button>
```

### Add Animation
```html
<div class="animate-fadeInUp">
    <!-- Apply animation classes -->
</div>
```

---

**Last Updated**: 2024
**Status**: Active & Maintained ✅
