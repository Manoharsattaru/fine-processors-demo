# Fine Processors Website - Client Update Guide

## 📌 Quick Navigation

This document helps you understand exactly where and how to update the website content.

---

## 1️⃣ HOW TO UPDATE CONTACT INFORMATION

### Location: Bottom of the website (Contact Section)

**Current state:**
```html
<div class="contact-card">
    <div class="contact-icon">
        <i class="fas fa-phone"></i>
    </div>
    <h3>Phone</h3>
    <p><strong>TO BE UPDATED BY CLIENT</strong><br>Add phone numbers</p>
</div>
```

**What to do:**
Replace the `<p>` content with actual phone numbers:
```html
<p>+91-120-XXXXXX<br>+91-XXX-XXXXXXX</p>
```

---

## 2️⃣ HOW TO ADD YOUR TEAM MEMBERS' PHOTOS

### Location: Leadership Section (Middle of website)

**Current state:**
```html
<div class="leader-image-placeholder">
    <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
        <!-- SVG code here -->
    </svg>
    <span class="image-placeholder-text">CLIENT IMAGE</span>
</div>
```

**What to do:**

**Option A: Replace SVG with image tag**
```html
<div class="leader-image-placeholder">
    <img src="assets/images/sanjeev-kumar-gupta.jpg" alt="Er. Sanjeev Kumar Gupta">
</div>
```

**Option B: Create assets folder structure**
1. Create folder: `assets/images/`
2. Put your photos in this folder
3. Reference them in HTML

**Image specifications:**
- Format: JPG or PNG
- Size: 500×500px minimum
- Recommended: High quality, professional headshot

---

## 3️⃣ HOW TO ADD COMPANY HIGHLIGHTS/ACHIEVEMENTS

### Location: About Section (Below the 6 cards)

**Current state:**
```html
<div class="highlight-section">
    <h3>Company Highlights</h3>
    <div class="placeholder-card">
        <p><strong>TO BE UPDATED BY CLIENT:</strong> Key milestones, certifications, or achievements</p>
    </div>
</div>
```

**What to do:**
Replace the entire `placeholder-card` div with:

```html
<div class="about-grid">
    <div class="about-card">
        <div class="card-icon">
            <i class="fas fa-certificate"></i>
        </div>
        <h3>Your Achievement Title</h3>
        <p>Description of your achievement or certification.</p>
    </div>
    
    <div class="about-card">
        <div class="card-icon">
            <i class="fas fa-award"></i>
        </div>
        <h3>Another Achievement</h3>
        <p>Details about this milestone or recognition.</p>
    </div>
</div>
```

**Available Icons:**
Visit https://fontawesome.com/icons to find icon names:
- `<i class="fas fa-certificate"></i>` - Certificate
- `<i class="fas fa-award"></i>` - Award
- `<i class="fas fa-star"></i>` - Star
- `<i class="fas fa-trophy"></i>` - Trophy
- `<i class="fas fa-check-circle"></i>` - Check Circle
- And many more...

---

## 4️⃣ HOW TO ADD MORE TEAM MEMBERS

### Location: Leadership Section

**Current state:**
Two leader cards are displayed for Er. Sanjeev Kumar Gupta and Mrs. Sapna Deen Dayal Gupta

**What to do:**
In the `leadership-grid` div, add another card:

```html
<div class="leader-card">
    <div class="leader-image-placeholder">
        <img src="assets/images/new-member.jpg" alt="New Team Member">
    </div>
    <div class="leader-info">
        <h3>New Team Member Name</h3>
        <p class="position">Position/Designation</p>
        <p class="description">Brief biography or professional background of the team member.</p>
        <div class="expertise-tags">
            <span>Skill 1</span>
            <span>Skill 2</span>
            <span>Skill 3</span>
        </div>
    </div>
</div>
```

---

## 5️⃣ HOW TO ADD FACILITY SPECIFICATIONS

### Location: Operations Section

**Current state:**
```html
<div class="infrastructure-expansion">
    <h3>New Facility Specifications</h3>
    <div class="placeholder-card">
        <p><strong>TO BE UPDATED BY CLIENT:</strong> Add specifications, capacity details, technology stack, and facility images/diagrams</p>
    </div>
</div>
```

**What to do:**
Replace with your facilities information:

```html
<div class="infrastructure-expansion">
    <h3>New Facility Specifications</h3>
    <div class="operation-item" style="background: #f5f7fa; padding: 2rem; border-radius: 12px; margin-top: 1rem;">
        <h4>Advanced Manufacturing Capacity</h4>
        <ul style="margin-top: 1rem; color: #666;">
            <li>Production Capacity: XX units per year</li>
            <li>24/7 Production Capability</li>
            <li>Advanced Filling & Capping Equipment</li>
            <li>State-of-the-art Quality Control</li>
            <li>Temperature & Humidity Control</li>
        </ul>
    </div>
    <div class="operation-item" style="background: #f5f7fa; padding: 2rem; border-radius: 12px; margin-top: 1rem;">
        <h4>Technology Integration</h4>
        <ul style="margin-top: 1rem; color: #666;">
            <li>ERP System for Production Management</li>
            <li>Automated Packaging Systems</li>
            <li>Real-time Quality Monitoring</li>
            <li>Data Analytics & Reporting</li>
        </ul>
    </div>
</div>
```

---

## 6️⃣ HOW TO ADD SUSTAINABILITY INITIATIVES

### Location: Vision Section

**Current state:**
```html
<div class="sustainability-expansion">
    <h3>Sustainability Initiatives & Metrics</h3>
    <div class="placeholder-card">
        <p><strong>TO BE UPDATED BY CLIENT:</strong> Add specific sustainability metrics, certifications, and ongoing initiatives with impact measurements</p>
    </div>
</div>
```

**What to do:**
Replace with your sustainability data:

```html
<div class="sustainability-expansion">
    <h3>Sustainability Initiatives & Metrics</h3>
    <div class="about-grid" style="margin-top: 1.5rem;">
        <div class="about-card">
            <h3>Waste Management</h3>
            <p><strong>75% waste reduction</strong> achieved through recycling programs</p>
            <ul style="color: #666; font-size: 0.9rem; margin-top: 1rem;">
                <li>✓ Zero landfill initiative</li>
                <li>✓ Packaging material reuse</li>
            </ul>
        </div>
        
        <div class="about-card">
            <h3>Water Conservation</h3>
            <p><strong>45% water savings</strong> through treatment and recycling</p>
            <ul style="color: #666; font-size: 0.9rem; margin-top: 1rem;">
                <li>✓ RO plant for recycling</li>
                <li>✓ Rainwater harvesting</li>
            </ul>
        </div>
        
        <div class="about-card">
            <h3>Energy Efficiency</h3>
            <p><strong>30% energy reduction</strong> via solar and LED installation</p>
            <ul style="color: #666; font-size: 0.9rem; margin-top: 1rem;">
                <li>✓ Solar power integration</li>
                <li>✓ Energy-efficient machinery</li>
            </ul>
        </div>
    </div>
</div>
```

---

## 7️⃣ HOW TO ADD ADDITIONAL GROUP COMPANIES

### Location: Group Overview Section

**Current state:**
```html
<div class="group-expansion">
    <h3>Other Group Companies</h3>
    <div class="placeholder-card">
        <p><strong>TO BE UPDATED BY CLIENT:</strong> Add information about other group companies, divisions, or associated entities</p>
    </div>
</div>
```

**What to do:**
Replace with your group companies information:

```html
<div class="group-expansion">
    <h3>Other Group Companies</h3>
    <div class="about-grid" style="margin-top: 1.5rem;">
        <div class="about-card">
            <div class="card-icon">
                <i class="fas fa-leaf"></i>
            </div>
            <h3>Herbal Concepts Pvt Ltd</h3>
            <p>Parent company with focus on herbal formulations and natural products manufacturing.</p>
        </div>
        
        <div class="about-card">
            <div class="card-icon">
                <i class="fas fa-factory"></i>
            </div>
            <h3>Company Name 2</h3>
            <p>Brief description of this company and its operations within the group.</p>
        </div>
        
        <div class="about-card">
            <div class="card-icon">
                <i class="fas fa-industry"></i>
            </div>
            <h3>Company Name 3</h3>
            <p>Description of operations, focus area, and contribution to the group.</p>
        </div>
    </div>
</div>
```

---

## 8️⃣ HOW TO ADD A CONTACT FORM

### Location: Contact Section

**Current state:**
```html
<div class="contact-form-section">
    <h3>Get in Touch</h3>
    <div class="placeholder-card">
        <p><strong>TO BE UPDATED BY CLIENT:</strong> Add contact form or inquiry system</p>
    </div>
</div>
```

**What to do:**
Replace with a simple contact form:

```html
<div class="contact-form-section">
    <h3>Get in Touch</h3>
    <form style="max-width: 600px; margin: 2rem auto; padding: 2rem; background: white; border-radius: 12px; box-shadow: 0 5px 20px rgba(0,0,0,0.08);">
        <div style="margin-bottom: 1.5rem;">
            <label style="display: block; margin-bottom: 0.5rem; font-weight: 600; color: #333;">Name</label>
            <input type="text" placeholder="Your Name" required style="width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 6px; font-size: 1rem;">
        </div>
        
        <div style="margin-bottom: 1.5rem;">
            <label style="display: block; margin-bottom: 0.5rem; font-weight: 600; color: #333;">Email</label>
            <input type="email" placeholder="your@email.com" required style="width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 6px; font-size: 1rem;">
        </div>
        
        <div style="margin-bottom: 1.5rem;">
            <label style="display: block; margin-bottom: 0.5rem; font-weight: 600; color: #333;">Message</label>
            <textarea placeholder="Your message here..." rows="5" required style="width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 6px; font-size: 1rem; font-family: inherit;"></textarea>
        </div>
        
        <button type="submit" class="cta-button" style="width: 100%;">Send Message</button>
    </form>
</div>
```

---

## 🔄 BEFORE & AFTER EXAMPLES

### Example 1: Updating Contact Email

**BEFORE:**
```html
<div class="contact-card">
    <h3>Email</h3>
    <p><strong>TO BE UPDATED BY CLIENT</strong><br>Add email addresses</p>
</div>
```

**AFTER:**
```html
<div class="contact-card">
    <h3>Email</h3>
    <p>info@fineprocessors.com<br>partnerships@fineprocessors.com</p>
</div>
```

### Example 2: Adding Certification to About Section

**BEFORE:**
```html
<div class="about-card">
    <div class="card-icon">
        <i class="fas fa-certificate"></i>
    </div>
    <h3>Your Achievement Title</h3>
    <p>Description of your achievement.</p>
</div>
```

**AFTER (with real data):**
```html
<div class="about-card">
    <div class="card-icon">
        <i class="fas fa-certificate"></i>
    </div>
    <h3>ISO 9001:2015 Certified</h3>
    <p>Quality management system certified and compliant with international standards.</p>
</div>
```

---

## 📋 CHECKLIST FOR UPDATES

As you update the website, check off these items:

- [ ] Add Er. Sanjeev Kumar Gupta's photo
- [ ] Add Mrs. Sapna Deen Dayal Gupta's photo  
- [ ] Update phone numbers in Contact section
- [ ] Update email addresses in Contact section
- [ ] Add company highlights/certifications
- [ ] Add facility specifications
- [ ] Add sustainability metrics
- [ ] Add other group companies (if applicable)
- [ ] Add any additional team members
- [ ] Set up contact form (or use external service)
- [ ] Update social media links in footer
- [ ] Test on mobile devices
- [ ] Check all links work correctly

---

## 🎨 COMMON CUSTOMIZATIONS

### Change Primary Color (Cyan to your brand color)

Open `css/style.css` and find:
```css
:root {
    --primary-color: #00d4ff;  /* Change this value */
}
```

**Popular colors:**
- Blue: `#0066cc`
- Green: `#00aa44`
- Purple: `#9933cc`
- Orange: `#ff6600`
- Red: `#cc0000`

### Change Company Name Site-wide

Use Find & Replace (Ctrl+H) in your text editor:
- Find: `Fine Processors`
- Replace with: Your company name

### Change Logo

Edit navbar section in HTML:
```html
<div class="logo">
    <i class="fas fa-industry"></i>  <!-- Change this icon -->
    <span>Fine Processors</span>       <!-- Change this text -->
</div>
```

---

## ❓ FREQUENTLY ASKED QUESTIONS

**Q: How do I add a new section?**
A: Copy an existing section, update the ID and content, then add it to the navigation menu.

**Q: Can I change the layout?**
A: Yes! Modify the grid columns in `css/style.css` using `grid-template-columns`.

**Q: How do I add more photos to the gallery?**
A: Create an assets/images folder and reference the image paths in the HTML.

**Q: Can I remove a section?**
A: Yes! Simply delete the entire `<section>` tag and remove it from the navigation menu.

**Q: How do I add a YouTube video?**
A: Use an `<iframe>` tag within any section, like:
```html
<iframe width="100%" height="500" src="https://www.youtube.com/embed/VIDEO_ID"></iframe>
```

---

## 📞 SUPPORT

All placeholder sections are clearly marked with:
```
TO BE UPDATED BY CLIENT
```

Search for this text in the HTML to find all sections needing your input.

---

**Website ready for customization! 🎉**
