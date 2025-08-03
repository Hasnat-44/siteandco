# CSS Organization Guide

This document outlines the CSS architecture and organization for the Site & Co. website.

## 📁 File Structure

```
css/
├── styles.css          # Main stylesheet (33KB)
├── responsive.css      # Media queries and responsive styles (7KB)
└── README.md          # This documentation file
```

## 🎨 CSS Custom Properties (Design System)

### Color Palette
```css
/* Primary Colors */
--primary-color: #1e3a8a;      /* Navy Blue */
--primary-dark: #1e40af;       /* Darker Navy */
--primary-light: #3b82f6;      /* Light Blue */
--primary-lighter: #dbeafe;    /* Very Light Blue */

/* Secondary Colors */
--secondary-color: #64748b;    /* Slate Gray */
--accent-color: #f59e0b;       /* Amber */
--accent-light: #fef3c7;       /* Light Amber */

/* Text Colors */
--text-dark: #1f2937;          /* Dark Gray */
--text-light: #6b7280;         /* Medium Gray */
--text-lighter: #9ca3af;       /* Light Gray */

/* Background Colors */
--white: #ffffff;
--light-gray: #f8fafc;
--gray-50: #f9fafb;
--gray-100: #f3f4f6;
--gray-200: #e5e7eb;

/* Status Colors */
--success-color: #10b981;      /* Green */
--error-color: #ef4444;        /* Red */
--warning-color: #f59e0b;      /* Amber */
--info-color: #3b82f6;         /* Blue */
```

### Spacing System
```css
--space-xs: 0.25rem;    /* 4px */
--space-sm: 0.5rem;     /* 8px */
--space-md: 1rem;       /* 16px */
--space-lg: 1.5rem;     /* 24px */
--space-xl: 2rem;       /* 32px */
--space-2xl: 3rem;      /* 48px */
--space-3xl: 4rem;      /* 64px */
--space-4xl: 5rem;      /* 80px */
```

### Typography
```css
--font-family: 'Inter', sans-serif;
--font-size-xs: 0.75rem;    /* 12px */
--font-size-sm: 0.875rem;   /* 14px */
--font-size-base: 1rem;     /* 16px */
--font-size-lg: 1.125rem;   /* 18px */
--font-size-xl: 1.25rem;    /* 20px */
--font-size-2xl: 1.5rem;    /* 24px */
--font-size-3xl: 1.875rem;  /* 30px */
--font-size-4xl: 2.25rem;   /* 36px */
--font-size-5xl: 3rem;      /* 48px */
```

### Shadows
```css
--shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
--shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
--shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
--shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
--shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
```

### Border Radius
```css
--radius-sm: 4px;
--radius-md: 8px;
--radius-lg: 12px;
--radius-xl: 16px;
--radius-full: 9999px;
```

### Transitions
```css
--transition-fast: 0.15s ease;
--transition-normal: 0.3s ease;
--transition-slow: 0.5s ease;
```

## 📱 Responsive Breakpoints

### Mobile First Approach
- **Base**: 0px and up (mobile-first)
- **Tablet**: 768px and up
- **Desktop**: 1024px and up
- **Large Desktop**: 1200px and up

### Media Query Structure
```css
/* Mobile styles (default) */
.element { /* mobile styles */ }

/* Tablet and up */
@media (min-width: 768px) {
    .element { /* tablet styles */ }
}

/* Desktop and up */
@media (min-width: 1024px) {
    .element { /* desktop styles */ }
}

/* Large desktop and up */
@media (min-width: 1200px) {
    .element { /* large desktop styles */ }
}
```

## 🛠️ Utility Classes

### Spacing Utilities
```css
/* Margin */
.mb-1, .mb-2, .mb-3, .mb-4, .mb-5
.mt-1, .mt-2, .mt-3, .mt-4, .mt-5
.ml-1, .ml-2, .ml-3
.mr-1, .mr-2, .mr-3

/* Padding */
.p-1, .p-2, .p-3, .p-4, .p-5
.pt-1, .pt-2, .pt-3, .pt-4, .pt-5
.pb-1, .pb-2, .pb-3, .pb-4, .pb-5
.px-1, .px-2, .px-3, .px-4
.py-1, .py-2, .py-3, .py-4, .py-5
```

### Display Utilities
```css
.d-none, .d-block, .d-inline, .d-inline-block
.d-flex, .d-grid
```

### Flex Utilities
```css
.flex-row, .flex-column, .flex-wrap, .flex-nowrap
.justify-start, .justify-center, .justify-end, .justify-between
.align-start, .align-center, .align-end
```

### Border Radius Utilities
```css
.rounded-sm, .rounded, .rounded-lg, .rounded-xl, .rounded-full
```

### Shadow Utilities
```css
.shadow-sm, .shadow, .shadow-md, .shadow-lg, .shadow-xl
```

## 📄 File Organization

### styles.css (Main Stylesheet)
- **CSS Custom Properties** (Design System)
- **Reset and Base Styles**
- **Typography**
- **Layout Components**
- **Navigation**
- **Page Headers**
- **Service Cards**
- **Pricing Tables**
- **Portfolio Grid**
- **Contact Forms**
- **Footer**
- **Utility Classes**

### responsive.css (Media Queries)
- **Tablet Styles** (768px+)
- **Desktop Styles** (1024px+)
- **Large Desktop Styles** (1200px+)
- **Mobile Landscape** (height < 500px)
- **Print Styles**

## 🔗 File Linking

### Homepage (index.html)
```html
<link rel="stylesheet" href="css/styles.css">
<link rel="stylesheet" href="css/responsive.css">
```

### Subpages (pages/*.html)
```html
<link rel="stylesheet" href="../css/styles.css">
<link rel="stylesheet" href="../css/responsive.css">
```

## 🎯 Best Practices

### 1. Use CSS Custom Properties
```css
/* ✅ Good */
.button {
    background-color: var(--primary-color);
    padding: var(--space-md) var(--space-xl);
    border-radius: var(--radius-md);
    transition: var(--transition-normal);
}

/* ❌ Avoid */
.button {
    background-color: #1e3a8a;
    padding: 16px 32px;
    border-radius: 8px;
    transition: 0.3s ease;
}
```

### 2. Mobile First Approach
```css
/* ✅ Good - Mobile First */
.card {
    padding: var(--space-md);
}

@media (min-width: 768px) {
    .card {
        padding: var(--space-xl);
    }
}

/* ❌ Avoid - Desktop First */
.card {
    padding: var(--space-xl);
}

@media (max-width: 767px) {
    .card {
        padding: var(--space-md);
    }
}
```

### 3. Consistent Spacing
```css
/* ✅ Good - Use spacing system */
.section {
    padding: var(--space-3xl) 0;
    margin-bottom: var(--space-2xl);
}

/* ❌ Avoid - Arbitrary values */
.section {
    padding: 64px 0;
    margin-bottom: 48px;
}
```

### 4. Semantic Class Names
```css
/* ✅ Good - Semantic */
.contact-form { }
.service-card { }
.portfolio-grid { }

/* ❌ Avoid - Generic */
.form { }
.card { }
.grid { }
```

## 📊 Performance Considerations

- **File Size**: styles.css (33KB), responsive.css (7KB)
- **Loading Order**: styles.css loads first, responsive.css loads second
- **Caching**: Both files can be cached separately
- **Minification**: Consider minifying for production

## 🔄 Maintenance

### Adding New Components
1. Add styles to `styles.css`
2. Add responsive styles to `responsive.css`
3. Use existing CSS custom properties
4. Follow naming conventions
5. Test across all breakpoints

### Updating Design System
1. Modify CSS custom properties in `:root`
2. Update all instances throughout the codebase
3. Test visual consistency
4. Update this documentation

---

**Last Updated**: August 2024
**Version**: 1.0 