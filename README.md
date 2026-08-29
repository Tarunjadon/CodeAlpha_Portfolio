# Tarun Jadon - Personal Portfolio Website

A modern, responsive dark-themed personal portfolio website for **Tarun Jadon**, a **3rd-semester B.Tech Computer Science student**.

Designed and built using **HTML5**, **CSS3**, and **JavaScript (ES6+)** with zero heavy external dependencies.

---

## 🌟 Key Features

- 🌙 **Modern Dark & Light Mode Theme**: Automatic system detection with a manual theme toggle button and `localStorage` persistence.
- 📱 **Mobile-First Responsive Design**: Optimized across mobile screens (375px), tablets (768px), and wide desktop displays.
- ⚡ **Performance & Smooth Scroll**: Pure CSS smooth scrolling and active header navigation indicators.
- ✨ **Scroll-Driven Reveal Animations**: Powered by `IntersectionObserver` for seamless section entry transitions.
- 💎 **Glassmorphism Design Tokens**: Glowing accent borders, translucent card surfaces (`backdrop-filter: blur()`), and code syntax widgets.
- 📄 **Interactive Modals**: Embedded Resume Preview modal, C++ OOP Code snippet modal, and Hamming Code Error Detection logic overview.
- 📧 **Interactive Contact Form**: Client-side validation and feedback notifications.

---

## 📁 Project File Structure

```text
tarun-portfolio/
├── index.html        # Main semantic HTML5 markup
├── styles.css        # CSS3 variables, glassmorphism design tokens, and media queries
├── script.js        # DOM interactions, theme toggle, scroll observer & modals
└── README.md         # Documentation & Bonus Deployment Instructions
```

---

## 🚀 Local Development & Preview

### Option 1: Double Click `index.html`
Simply double-click the `index.html` file in your file explorer to open it in any modern browser (Chrome, Edge, Safari, Firefox).

### Option 2: Run a Local Development Server (Recommended)
Using Python or Node.js:

```bash
# Python 3
python3 -m http.server 8000

# Node npx http-server
npx http-server .
```
Then open `http://localhost:8000` in your web browser.

---

## 🌐 Bonus: Deployment Guides

### 🐱 Deploying on GitHub Pages (Free)

1. **Initialize Git & Commit**:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   ```

2. **Create a GitHub Repository**:
   - Go to [GitHub.com](https://github.com) -> New Repository.
   - Name it `tarun-portfolio` or `tarunjadon.github.io`.

3. **Push Code to GitHub**:
   ```bash
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/tarun-portfolio.git
   git push -u origin main
   ```

4. **Enable GitHub Pages**:
   - Go to your repository on GitHub -> **Settings** -> **Pages**.
   - Under **Build and deployment** -> Source: Select **Deploy from a branch**.
   - Branch: Select `main` / `/ (root)`.
   - Click **Save**. Your site will be published at `https://YOUR_USERNAME.github.io/tarun-portfolio/` in 1-2 minutes!

---

### ⚡ Deploying on Netlify (Free & Automated)

#### Method A: Drag & Drop (Super Fast)
1. Visit [Netlify Drop](https://app.netlify.com/drop).
2. Drag and drop the `tarun-portfolio` folder directly into the browser upload box.
3. Netlify will instantly host your site and provide a custom live URL (e.g., `tarun-jadon.netlify.app`).

#### Method B: Netlify CLI
```bash
npx netlify-cli deploy --prod
```
Follow the interactive prompt to publish your site instantly.

---

## 🛠️ Personalization Instructions

1. **Update Placeholders**:
   - Replace `[Your College/University Name]` in `index.html` with your actual college name.
   - Replace `[City, Country]` with your current location.
   - Replace `placeholder@example.com` with your contact email.
   - Add your actual GitHub and LinkedIn profile links.

2. **Add Resume PDF**:
   - Save your resume file as `Tarun_Jadon_Resume.pdf` in this directory.
   - Update the resume download link in `index.html`.
