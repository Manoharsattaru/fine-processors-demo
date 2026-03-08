# Quick Reference Guide - Fine Processors Website

## 🎨 Color Palette

### Primary Colors
```
Cyan Blue:      #00d4ff  (Main brand color)
Dark Cyan:      #00a8cc  (Hover state)
Red Accent:     #ff6b6b  (Secondary accent)
Gold Accent:    #ffd93d  (Highlights)
```

### Background Colors
```
Dark Background: #0f1419  (Dark sections)
Light Background: #ffffff (Light sections)
Gray Background: #f5f7fa  (Card backgrounds)
Text Dark:       #1a1a1a  (Main text)
Text Gray:       #666666  (Secondary text)
Text Light:      #ffffff  (Light text)
```

### How to Use Colors in Content
```html
<!-- Text with primary color -->
<span style="color: #00d4ff;">Your text here</span>

<!-- Background with primary color -->
<div style="background: #00d4ff;">Content</div>

<!-- Gradient background -->
<div style="background: linear-gradient(135deg, #00d4ff, #00a8cc);">
    Gradient content
</div>
```

---

## 🎯 Font Awesome Icons - Most Used in This Site

### Business & Industry
```
Industry:        <i class="fas fa-industry"></i>
Factory:         <i class="fas fa-factory"></i>
Building:        <i class="fas fa-building"></i>
Map Marker:      <i class="fas fa-map-marker-alt"></i>
Location:        <i class="fas fa-map-location-dot"></i>
```

### Quality & Achievement
```
Award:           <i class="fas fa-award"></i>
Trophy:          <i class="fas fa-trophy"></i>
Certificate:     <i class="fas fa-certificate"></i>
Check Circle:    <i class="fas fa-check-circle"></i>
Medal:           <i class="fas fa-medal"></i>
Star:            <i class="fas fa-star"></i>
```

### Sustainability & Health
```
Leaf:            <i class="fas fa-leaf"></i>
Recycle:         <i class="fas fa-recycle"></i>
Droplet (Water): <i class="fas fa-droplet"></i>
Wind/Energy:     <i class="fas fa-wind"></i>
Tree:            <i class="fas fa-tree"></i>
```

### Communication
```
Phone:           <i class="fas fa-phone"></i>
Envelope/Email:  <i class="fas fa-envelope"></i>
Comments/Chat:   <i class="fas fa-comments"></i>
Address:         <i class="fas fa-address-card"></i>
Globe/Website:   <i class="fas fa-globe"></i>
```

### People & Team
```
User:            <i class="fas fa-user"></i>
Users/Team:      <i class="fas fa-people-group"></i>
Handshake:       <i class="fas fa-handshake"></i>
Head/Person:     <i class="fas fa-head"></i>
```

### Business Performance
```
Chart Line:      <i class="fas fa-chart-line"></i>
Chart Bar:       <i class="fas fa-chart-bar"></i>
Trending Up:     <i class="fas fa-arrow-trending-up"></i>
Graph:           <i class="fas fa-arrow-up-right-dots"></i>
```

### Misc
```
Rocket:          <i class="fas fa-rocket"></i>
Gear/Settings:   <i class="fas fa-gear"></i>
Lightning:       <i class="fas fa-bolt"></i>
Microchip/Tech:  <i class="fas fa-microchip"></i>
History/Legacy:  <i class="fas fa-history"></i>
```

### Social Media
```
LinkedIn:        <i class="fab fa-linkedin"></i>
Facebook:        <i class="fab fa-facebook"></i>
Twitter:         <i class="fab fa-twitter"></i>
Instagram:       <i class="fab fa-instagram"></i>
YouTube:         <i class="fab fa-youtube"></i>
```

---

## 📐 Responsive Breakpoints

### Device Sizes (from css/style.css)

```
Desktop Large:   1920px and above
Desktop:         1024px to 1920px
Tablet:          768px to 1024px
Mobile:          320px to 768px
```

### How to add responsive styles:

```css
/* Default (mobile first) */
.my-element {
    font-size: 1rem;
}

/* Tablets and up */
@media (min-width: 768px) {
    .my-element {
        font-size: 1.2rem;
    }
}

/* Desktop and up */
@media (min-width: 1024px) {
    .my-element {
        font-size: 1.5rem;
    }
}
```

---

## 🎬 Animation Classes

### Pre-built Animations (in CSS)

```css
slideInLeft      - Elements slide in from left
slideInRight     - Elements slide in from right
fadeInDown       - Fade in while moving down
fadeInUp         - Fade in while moving up
scaleUp          - Scale up animation
float            - Gentle up-and-down movement
pulse            - Breathing effect
smokeRise        - Smoke rising animation
spin             - Spinning animation
```

### Apply animations to new elements:

```html
<!-- Add animation on page load -->
<div class="about-card" style="animation: scaleUp 0.5s ease;">
    Content here
</div>

<!-- Custom animation -->
<div style="animation: slideInLeft 1s ease; animation-delay: 0.2s;">
    Content
</div>
```

---

## 📏 Typography Reference

### Font Family
```
Primary Font: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
```

### Font Sizes
```
H1: 3.5rem  (56px) - Hero title
H2: 2.5rem  (40px) - Section headers
H3: 1.5rem  (24px) - Card headers
H4: 1.25rem (20px) - Subheaders
p:  1rem    (16px) - Body text
```

### Line Heights
```
Headings: 1.2    (Tight spacing)
Body:     1.8    (Comfortable reading)
```

### Font Weights
```
Regular:   400
Medium:    500
Semibold:  600
Bold:      700
```

---

## 🔧 Common HTML Elements Used

### Cards
```html
<div class="about-card">
    <div class="card-icon">
        <i class="fas fa-icon-name"></i>
    </div>
    <h3>Title</h3>
    <p>Description</p>
</div>
```

### Vision Cards
```html
<div class="vision-card">
    <div class="vision-card-icon">
        <i class="fas fa-icon-name"></i>
    </div>
    <h3>Title</h3>
    <p>Description</p>
</div>
```

### Group Cards
```html
<div class="group-card">
    <div class="group-icon">
        <i class="fas fa-icon-name"></i>
    </div>
    <h3>Title</h3>
    <p class="group-value">Value</p>
    <p>Description</p>
</div>
```

### Contact Cards
```html
<div class="contact-card">
    <div class="contact-icon">
        <i class="fas fa-icon-name"></i>
    </div>
    <h3>Title</h3>
    <p>Information</p>
</div>
```

### Buttons
```html
<!-- Primary Button -->
<a href="#" class="cta-button">Click Me</a>

<!-- Secondary Button -->
<a href="#" class="cta-button secondary">Click Me</a>

<!-- In CTA Section -->
<a href="#" class="cta-button primary">Click Me</a>
```

---

## 📝 Spacing & Measurements

### Padding
```
Small:    0.5rem (8px)
Medium:   1rem   (16px)
Large:    1.5rem (24px)
XLarge:   2rem   (32px)
```

### Gaps (between elements)
```
Small Gap:    0.5rem
Medium Gap:   1rem
Large Gap:    1.5rem
XL Gap:       2rem
Grid Gap:     2.5rem to 3rem
```

### Margins
```
Default:      1rem (16px)
Section:      3rem (48px) top/bottom
```

---

## 🎪 Shadow Effects

### Box Shadows (CSS)

```css
/* Subtle shadow */
box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);

/* Strong shadow (on hover) */
box-shadow: 0 10px 40px rgba(0, 212, 255, 0.1);

/* No shadow (default) */
box-shadow: none;
```

### Apply to new elements:
```html
<div style="box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08); padding: 20px;">
    Content here
</div>
```

---

## 🔗 External Resources

### Icons (Font Awesome)
- Icon Library: https://fontawesome.com/icons
- Search tool: https://fontawesome.com/search

### Image Hosting (Free)
- Unsplash: https://unsplash.com
- Pexels: https://pexels.com
- Pixabay: https://pixabay.com

### Color Tools
- Color Picker: https://colorpicker.com
- Palette Generator: https://coolors.co

### Web Performance
- Image Compression: https://tinypng.com
- Performance Test: https://gtmetrix.com

---

## 📋 File Paths Reference

### From index.html:
```
CSS:        css/style.css
JavaScript: js/script.js
Images:     assets/images/  (create this folder)
```

### When adding images:
```html
<!-- Correct paths -->
<img src="assets/images/photo.jpg" alt="Description">
<img src="assets/images/logo.png" alt="Logo">

<!-- After uploading to assets/images/ -->
```

---

## ✏️ Text Formatting Templates

### Leadership Bio Template
```
[Name] brings [X] years of experience in [field]. 
Specialized in [area 1], [area 2], and [area 3].
[He/She] has led initiatives in [achievement 1] and [achievement 2].
```

### Company Info Template
```
[Company] is committed to [mission].
With a focus on [key area], our team delivers [value proposition].
Since [year], we have [key achievement] serving [market/clients].
```

### Achievement Template
```
[Achievement Title]
Achieved [X%] improvement in [metric]
Through [method/process], we accomplished [result]
```

---

## 🎯 Common Edits Quick Links

1. **Update Phone/Email**: Find `<div class="contact-card">` → Update `<p>` content
2. **Add Team Photo**: Find `leader-image-placeholder` → Replace SVG with `<img>`
3. **Change Colors**: Open `css/style.css` → Edit `:root` CSS variables
4. **Add Achievement**: Find `highlight-section` → Add new `about-card`
5. **Add Facility Info**: Find `infrastructure-expansion` → Update content
6. **Change Logo Icon**: Find `.logo i` class → Change Font Awesome icon code

---

## 🚀 Performance Tips

### Image Optimization
```
Web-ready size:     1200px max width
Format:             JPG for photos, PNG for graphics
Compression:        Use TinyPNG or similar
File size:          Keep under 100KB each
```

### CSS Best Practices
```
Minimize animations  on mobile
Use CSS classes instead of inline styles
Leverage existing color variables
Keep specificity low in selectors
```

### JavaScript Best Practices
```
Use event delegation
Avoid unnecessary DOM queries
Debounce scroll events
Lazy load images if added
```

---

## 📞 Getting More Icons

Visit Font Awesome: https://fontawesome.com/icons

**Search examples:**
- Type "factory" → Find factory icon
- Type "award" → Find award/achievement icons
- Type "leaf" → Find sustainability icons
- Type "chart" → Find performance icons

**Use the icon code like this:**
```html
<i class="fas fa-[icon-name]"></i>
```

---

## ✅ Pre-launch Checklist

- [ ] All text content updated
- [ ] All images added and optimized
- [ ] Phone and email numbers verified
- [ ] Social media links added
- [ ] Colors match brand guidelines
- [ ] Tested on mobile (320px minimum)
- [ ] Tested on tablet (768px)
- [ ] Tested on desktop (1920px)
- [ ] All links working
- [ ] No broken images
- [ ] Form functional (if added)
- [ ] Page loads under 3 seconds
- [ ] No console errors
- [ ] Accessibility checked

---

**Happy building! 🎉**

For more detailed instructions, see: CLIENT_UPDATE_GUIDE.md
