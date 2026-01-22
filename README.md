# 🚀 Portfolio Website - Lulusan SMK Komputer

<div align="center">

![Portfolio Preview](https://img.shields.io/badge/Portfolio-Website-blueviolet?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**Website portfolio profesional dengan desain modern, dark mode, dan animasi smooth**

[Live Demo](#) • [Features](#-features) • [Installation](#-installation) • [Customization](#-customization)

</div>

---

## 📸 Preview

Website portfolio ini menampilkan desain modern dengan gradient purple-blue yang eye-catching, dilengkapi dengan dark mode dan berbagai animasi interaktif.

### ✨ Highlights

- 🎨 **Modern Design** - Gradient colors, glassmorphism effects
- 🌓 **Dark Mode** - Toggle antara light dan dark theme
- 📱 **Fully Responsive** - Perfect di semua devices
- ⚡ **Smooth Animations** - Scroll animations, typing effects, parallax
- 🎯 **SEO Optimized** - Meta tags dan semantic HTML
- 💼 **Professional Layout** - Hero, About, Skills, Projects, Contact sections

---

## 🎯 Features

### 🏠 Hero Section
- Animated typing effect dengan multiple phrases
- Gradient text styling
- Call-to-action buttons
- Parallax background animation

### 👤 About Section
- Profile image dengan hover effects
- Animated statistics counter
- Professional description layout

### 💪 Skills Section
- Categorized skills (Frontend, Backend, Tools)
- Animated progress bars dengan shimmer effect
- Percentage indicators
- Scroll-triggered animations

### 🎨 Projects Section
- Grid layout untuk project showcase
- Hover effects dengan scale dan shadow
- Technology tags
- Links untuk demo dan source code

### 📧 Contact Section
- Contact information dengan icons
- Social media links
- Working contact form dengan validation
- Hover effects

### 🌙 Dark Mode
- Smooth theme transition
- LocalStorage persistence
- Dynamic icon changes
- CSS variables untuk easy customization

---

## 🛠️ Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling dengan CSS Variables
- **JavaScript (Vanilla)** - No frameworks, pure JS
- **Google Fonts** - Inter font family
- **Responsive Design** - Mobile-first approach

---

## 📦 Installation

### Prerequisites
- Web browser (Chrome, Firefox, Safari, Edge)
- Python 3 (untuk local server) atau web server lainnya

### Quick Start

1. **Clone repository**
```bash
git clone <repository-url>
cd belajar-web-pemula
```

2. **Start local server**
```bash
python3 -m http.server 8000
```

3. **Open browser**
```
http://localhost:8000
```

### Alternative Servers

**Using Node.js:**
```bash
npx http-server
```

**Using PHP:**
```bash
php -S localhost:8000
```

---

## 🎨 Customization

### 1. Personal Information

Edit `index.html`:
- Line 59: Ganti nama Anda
- Line 90-99: Update deskripsi About section
- Line 102-114: Ubah statistics numbers

### 2. Skills

Edit skill percentages di `index.html` (Line 123-212):
```html
<div class="skill-name">
    <span>Your Skill</span>
    <span>90%</span>
</div>
<div class="skill-bar">
    <div class="skill-progress" style="--skill-width: 90%"></div>
</div>
```

### 3. Projects

1. Upload project images ke folder `images/`
2. Update project cards di `index.html` (Line 217-277)
3. Ganti links dengan URL yang sebenarnya

### 4. Contact Information

Edit di `index.html` (Line 287-312):
- Email address
- WhatsApp number
- Location
- Social media links

### 5. Colors & Styling

Edit CSS variables di `style.css`:
```css
:root {
  --bg-accent: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --text-accent: #667eea;
  /* Customize your colors here */
}
```

### 6. Profile Photo

1. Upload foto ke `images/profile.jpg`
2. Update src di `index.html` line 85

---

## 📁 Project Structure

```
belajar-web-pemula/
├── index.html          # Main HTML file
├── style.css           # Styling & design system
├── script.js           # JavaScript functionality
├── images/             # Project images
│   ├── project1.jpg
│   ├── project2.jpg
│   └── project3.jpg
└── README.md           # Documentation
```

---

## 🎯 Features Breakdown

### JavaScript Functionality

- ✅ Dark/Light mode toggle dengan localStorage
- ✅ Smooth scroll navigation
- ✅ Typing effect animation
- ✅ Scroll-triggered animations (Intersection Observer)
- ✅ Skill bars animation
- ✅ Stats counter animation
- ✅ Mobile menu toggle
- ✅ Form validation
- ✅ Parallax effects
- ✅ Navbar scroll effects

### CSS Features

- ✅ CSS Variables untuk theming
- ✅ Flexbox & Grid layouts
- ✅ Glassmorphism effects
- ✅ Gradient backgrounds
- ✅ Smooth transitions
- ✅ Hover effects
- ✅ Responsive breakpoints
- ✅ Custom animations

---

## 📱 Responsive Design

Website fully responsive untuk:
- 💻 **Desktop** - > 768px
- 📱 **Tablet** - 768px - 480px
- 📱 **Mobile** - < 480px

---

## 🚀 Deployment

### GitHub Pages

1. Push code ke GitHub repository
2. Go to Settings → Pages
3. Select branch dan folder
4. Save dan tunggu deployment

### Netlify

1. Drag & drop folder ke Netlify
2. Atau connect dengan GitHub repository
3. Auto-deploy on push

### Vercel

```bash
npm i -g vercel
vercel
```

---

## ✅ Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

---

## 📝 To-Do List

- [ ] Ganti placeholder content dengan data real
- [ ] Upload project screenshots yang sebenarnya
- [ ] Update contact information
- [ ] Add real social media links
- [ ] Test di berbagai devices
- [ ] Deploy ke hosting
- [ ] Add custom domain (optional)
- [ ] Add Google Analytics (optional)

---

## 🎓 Learning Resources

Project ini dibuat untuk belajar:
- HTML5 semantic elements
- CSS3 modern features
- Vanilla JavaScript
- Responsive design
- Web animations
- Dark mode implementation
- Form validation
- SEO best practices

---

## 🤝 Contributing

Contributions, issues, dan feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Lulusan SMK Komputer**

- 📧 Email: email@example.com
- 💼 LinkedIn: [Your LinkedIn](#)
- 🐙 GitHub: [@yourusername](#)
- 📷 Instagram: [@yourusername](#)

---

## 💡 Acknowledgments

- Design inspiration dari modern portfolio websites
- Icons dari emoji
- Fonts dari Google Fonts (Inter)
- Color palette dari gradient generators

---

## 📞 Support

Jika ada pertanyaan atau butuh bantuan:
- 📧 Email: email@example.com
- 💬 Open an issue di GitHub
- ⭐ Star repository ini jika bermanfaat!

---

<div align="center">

**Made with ❤️ and ☕ by Lulusan SMK Komputer**

⭐ Star this repo if you like it!

</div>
