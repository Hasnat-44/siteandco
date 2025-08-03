# 🎨 Logo Setup Guide

## **Quick Setup (Easiest Method)**

### Step 1: Prepare Your Logo
- **Format**: PNG, JPG, or SVG
- **Size**: 40px height (recommended)
- **Quality**: High resolution
- **Background**: Transparent PNG works best

### Step 2: Replace the Logo File
1. **Copy your logo** to the `images/` folder
2. **Rename it** to `logo.png`
3. **Replace** the existing `logo.png` file

### Step 3: Update Alt Text (Optional)
If you want to change the alt text, update these files:

**Homepage (index.html):**
```html
<img src="images/logo.png" alt="Your Company Name" class="logo">
```

**All other pages (pages/*.html):**
```html
<img src="../images/logo.png" alt="Your Company Name" class="logo">
```

## **📁 Files That Need Logo Updates**

### **Homepage:**
- `index.html` (2 locations - header & footer)

### **Subpages:**
- `pages/about.html` (2 locations)
- `pages/services.html` (2 locations)
- `pages/portfolio.html` (2 locations)
- `pages/contact.html` (2 locations)
- `pages/contact-google.html` (2 locations)

## **🎯 Logo Styling**

### **Current CSS Settings:**
```css
.logo {
    width: 40px;
    height: 40px;
    margin-right: var(--space-sm);
}
```

### **If Your Logo is Different Size:**
Update the CSS in `css/styles.css`:

```css
.logo {
    width: 50px;  /* Change to your logo width */
    height: 50px; /* Change to your logo height */
    margin-right: var(--space-sm);
}
```

## **📱 Responsive Logo**

### **Mobile Logo (Optional):**
If you want a different logo size on mobile, add this to `css/responsive.css`:

```css
@media (max-width: 768px) {
    .logo {
        width: 30px;
        height: 30px;
    }
}
```

## **🔧 Advanced Options**

### **SVG Logo (Best Quality):**
If you have an SVG logo:
1. Save it as `logo.svg`
2. Update all HTML references to use `.svg` extension
3. SVG logos scale perfectly at any size

### **Logo with Text:**
If your logo includes text, you might want to hide the text next to it:

```css
.logo-text {
    display: none; /* Hides "Site & Co." text */
}
```

### **Logo Only (No Text):**
To show only the logo without company name:

```css
.logo-text {
    display: none;
}
```

## **✅ Checklist**

- [ ] Logo file is in `images/` folder
- [ ] Logo is named `logo.png` (or update all HTML files)
- [ ] Logo size is appropriate (40px height recommended)
- [ ] Logo looks good on all pages
- [ ] Logo works on mobile devices
- [ ] Alt text is updated (optional)

## **🎨 Logo Best Practices**

### **Design Tips:**
- **Simple**: Clean, recognizable design
- **Scalable**: Works at small sizes
- **Contrast**: Visible against website background
- **Consistent**: Matches your brand colors

### **Technical Tips:**
- **PNG format**: Best for logos with transparency
- **High resolution**: At least 2x the display size
- **Square aspect**: Works best with current layout
- **File size**: Keep under 100KB for fast loading

## **🚀 Quick Commands**

### **To replace logo file:**
```bash
# Copy your logo to the images folder
cp /path/to/your/logo.png images/logo.png
```

### **To update all logo references:**
```bash
# Find all logo references
grep -r "logo.png" .
```

### **To check logo dimensions:**
```bash
# Check image dimensions (if you have ImageMagick)
identify images/logo.png
```

---

**Need help?** Just replace the `images/logo.png` file with your logo and it will appear everywhere automatically! 