# 🚀 Premium Personal Portfolio Website

A modern, fully responsive personal portfolio website built with **HTML5**, **CSS3**, and **JavaScript**. Designed with a premium, minimalistic aesthetic inspired by industry leaders like Apple, Tesla, Stripe, Vercel, and Linear.

---

## ✨ Features

### Design & Aesthetics
- 🎨 **Glassmorphism** UI with soft gradients
- 🌙 **Dark mode** by default + Light mode toggle
- 💎 Premium minimal design
- ✅ Fully responsive across all devices
- 🎭 Custom animated cursor
- ⚡ Fast loading with optimization
- ♿ Accessible (WCAG compliant HTML structure)
- 🔍 SEO-friendly with semantic HTML

### Sections
1. **Hero Section** – Profile image, dynamic typing animation, CTA buttons
2. **About Me** – Bio with animated statistics cards
3. **Education Timeline** – Visual timeline with schools/degrees
4. **Skills** – Tabbed interface with animated progress bars (7 categories)
5. **Experience** – Vertical timeline for work history
6. **Featured Projects** – 6 project cards with hover effects
7. **Certifications** – Grid of credential cards
8. **Achievements** – Award/recognition cards
9. **Photo Gallery** – Responsive masonry grid with lightbox
10. **Testimonials** – Auto-rotating carousel
11. **Blog** – Latest articles preview
12. **Resume** – Download section
13. **Contact** – Form + contact info + social links
14. **Footer** – Navigation, social icons, copyright

### Animations & Effects
- 🎬 Loading screen with progress bar
- 📊 Scroll progress indicator
- 🖱️ Custom cursor with follower
- 💫 Mouse glow effect
- ✨ Particles.js animated background
- 🎯 Scroll reveal animations
- 📈 Animated counter stats
- 📊 Skill bar fill animations
- 🎪 Testimonial carousel (auto-rotate)
- 🔼 Back-to-top button
- 💧 Ripple button effects
- 🌊 Parallax backgrounds
- ⌨️ Typing animation in hero
- 🎨 Smooth scrolling

### Interactive Features
- 📱 Hamburger mobile menu
- 🔀 Skills tab switcher
- 🌓 Dark/Light theme toggle (saved to localStorage)
- 📧 Contact form with validation
- 🖼️ Gallery lightbox
- 🎯 Active navigation on scroll
- 🔗 Smooth anchor scrolling

---

## 📂 Folder Structure

```
portfolio/
│
├── index.html          # Main HTML file
├── style.css           # All styles (1818 lines)
├── script.js           # All JavaScript (560 lines, 20 features)
├── README.md           # This file
│
└── assets/
    ├── images/         # Place your images here
    ├── icons/          # Place custom icons here
    ├── certificates/   # Certificate images
    └── resume/         # Resume PDF file
```

---

## 🚀 Getting Started

### 1. **Add Your Content**

The portfolio uses **dummy placeholder content**. Replace all placeholder text with your real information:

- **Personal Info**: Name, bio, tagline, contact details
- **Images**: Replace placeholder URLs with your own images
- **Projects**: Update project titles, descriptions, links
- **Skills**: Adjust skill names and percentages
- **Experience**: Add your real work history
- **Certifications**: Upload your certificate images
- **Resume**: Add your resume PDF to `assets/resume/`

### 2. **Update Images**

Current placeholders use:
- `https://picsum.photos/` – Random photos (hero, about, projects, gallery, testimonials)
- `https://placehold.co/` – Certificate placeholders

Replace these URLs with your own image paths:

```html
<!-- Example: Replace this -->
<img src="https://picsum.photos/seed/portrait/400/400" ... />

<!-- With your own image -->
<img src="assets/images/profile.jpg" ... />
```

### 3. **Add Your Resume**

Place your resume PDF in `assets/resume/resume.pdf` for the download links to work.

### 4. **Customize Colors**

Edit CSS variables in `style.css` (lines 7–42):

```css
:root {
  --accent-primary: #a78bfa;      /* Purple */
  --accent-secondary: #60a5fa;    /* Blue */
  /* Change these to your brand colors */
}
```

### 5. **Update Social Links**

Find and replace `href="#"` with your actual social media URLs:

```html
<a href="https://github.com/yourusername">...</a>
<a href="https://linkedin.com/in/yourusername">...</a>
```

### 6. **Configure Contact Form**

The form currently simulates submission. To make it functional:

1. Use a backend API (Node.js, PHP, etc.)
2. Use a service like [Formspree](https://formspree.io/), [Netlify Forms](https://www.netlify.com/products/forms/), or [EmailJS](https://www.emailjs.com/)
3. Update the form handler in `script.js` (line 394+)

---

## 🌐 Deployment

### Option 1: GitHub Pages (Free)
1. Push to GitHub
2. Go to Settings → Pages
3. Select branch and `/root` folder
4. Your site will be live at `https://username.github.io/portfolio/`

### Option 2: Netlify (Free)
1. Drag and drop the `portfolio/` folder to [Netlify Drop](https://app.netlify.com/drop)
2. Instant deployment with custom domain support

### Option 3: Vercel (Free)
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in the portfolio folder
3. Follow the prompts

---

## 🎨 Technologies Used

- **HTML5** – Semantic, accessible markup
- **CSS3** – Modern layout (Grid, Flexbox), animations, glassmorphism
- **JavaScript (ES6+)** – Vanilla JS, no frameworks
- **Font Awesome 6** – Icons
- **Google Fonts** – Inter + Poppins
- **Particles.js** – Animated background particles

---

## 📊 Statistics

- **843 lines** of HTML
- **1818 lines** of CSS
- **560 lines** of JavaScript
- **14 major sections**
- **20 JavaScript features**
- **100% responsive** (mobile, tablet, desktop)
- **0 dependencies** (except Font Awesome & Particles.js CDN)

---

## 🎯 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ⚠️ IE11 (not supported, requires polyfills)

---

## 📝 Customization Tips

### Change Typing Animation Roles
Edit the `roles` array in `script.js` (line 127):

```javascript
const roles = [
  'Your Role 1',
  'Your Role 2',
  'Your Role 3'
];
```

### Add More Skills Categories
1. Add a new tab button in HTML
2. Add a new `.skills-panel` section
3. Add skill cards with `--pct` CSS variable for percentages

### Adjust Animation Speed
Search for `transition` in CSS and adjust duration values.

---

## 🐛 Known Issues

- Custom cursor disabled on mobile (intentional for UX)
- Particles.js may impact performance on very old devices
- Contact form needs backend integration

---

## 📧 Support

For questions or issues, please check:
- HTML/CSS validation: [W3C Validator](https://validator.w3.org/)
- Accessibility: [WAVE Tool](https://wave.webaim.org/)

---

## 📄 License

This is a **placeholder portfolio template**. All content is dummy data.

**You are free to:**
- ✅ Use this template for personal or commercial projects
- ✅ Modify and customize as needed
- ✅ Remove attribution (optional)

**Please:**
- 🔄 Replace all placeholder content with your own
- 🖼️ Use your own images
- 📝 Update all dummy text

---

## 🌟 Credits

- **Design Inspiration**: Apple, Tesla, Stripe, Vercel, Linear
- **Icons**: [Font Awesome](https://fontawesome.com/)
- **Fonts**: [Google Fonts](https://fonts.google.com/)
- **Particles**: [Particles.js](https://vincentgarreau.com/particles.js/)
- **Placeholder Images**: [Picsum](https://picsum.photos/), [PlaceHolder](https://placehold.co/)

---

**Built with ❤️ for developers, by developers.**

*Remember: This is a starter template with placeholder content. Make it your own!* 🚀
