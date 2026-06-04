# 🎬 Hadras — Movie Recommendation Website
 
> A responsive, multi-page front-end website for discovering and rating movies, built with pure HTML5 and CSS3.
 
---
 
## 📌 Overview
 
**Hadras** is a movie recommendation web platform designed to help users discover top-rated films and upcoming releases. The site features an interactive home page with a curated movie grid, a star-rating system, a newsletter subscription section, a user feedback form, and a login page — all styled with a sleek dark cinema theme.
 
---
 
## 🌐 Live Pages
 
| Page | File | Description |
|------|------|-------------|
| 🏠 Home | `index.html` | Hero banner, movie grid, coming soon, newsletter, footer |
| 💬 Feedback | `feedback.html` | User feedback form with illustration |
| 🔐 Login | `login.html` | Login form with social login options |
 
---
 
## ✨ Features
 
- **Fixed responsive navbar** with smooth scroll and mobile hamburger menu
- **Hero section** with a full-bleed background image and call-to-action buttons
- **Top Picks movie grid** — 15 movies displayed in a responsive auto-fit CSS Grid
- **Interactive star rating system** for each movie (pure CSS, no JavaScript)
- **Coming Soon section** for upcoming releases
- **Newsletter subscription** form
- **Feedback page** with animated submit button and floating label inputs
- **Login page** with Facebook & Google social login buttons
- **Fully responsive** across desktop, tablet, and mobile (breakpoints at 1080px, 991px, 774px, 472px)
- **SVG illustrations** from unDraw for visual enhancement
---
 
## 🗂️ Project Structure
 
```
Hadras_Website/
│
├── index.html              # Main home page
├── feedback.html           # Feedback / contact page
├── login.html              # Login page
│
├── style.css               # Main stylesheet (home page)
├── stylebutton.css         # Animated button component styles
├── stylefeedback.css       # Feedback page styles
├── stylelogin.css          # Login page styles
│
├── img/                    # Movie poster images
│   ├── home1.png           # Hero banner image
│   ├── m1.jpg – m15.jpg    # Movie thumbnails (Top Picks)
│   └── c1.jpg              # Coming Soon image
│
├── undraw_horror_movie_3988.svg        # SVG illustration
├── undraw_movie_night_re_9umk.svg      # SVG illustration (feedback page)
└── undraw_video_streaming_re_v3qg.svg  # SVG illustration
```
 
---
 
## 🛠️ Technologies Used
 
| Technology | Usage |
|------------|-------|
| **HTML5** | Page structure and semantic markup |
| **CSS3** | Styling, animations, transitions, and layout |
| **CSS Grid** | Responsive movie card grid layout |
| **CSS Flexbox** | Navbar, footer, and form alignment |
| **CSS Custom Properties** | Theme variables (colors, backgrounds) |
| **Google Fonts** | Poppins, Montserrat, Kablammo typefaces |
| **Boxicons** | Icon library for UI elements |
| **unDraw SVGs** | Open-source illustrations |
 
---
 
## 📱 Responsive Design
 
The website is fully responsive and adapts to all screen sizes:
 
- **Desktop** (> 1080px) — full layout with wide padding
- **Tablet** (≤ 991px) — adjusted padding and font sizes
- **Mobile** (≤ 774px) — hamburger menu, stacked navbar
- **Small Mobile** (≤ 472px) — condensed hero, single-column footer
---
 
## 🎨 Design System
 
| Element | Value |
|---------|-------|
| Primary Color | `#0d2bee` (Blue) |
| Background | `#020307` (Near Black) |
| Text | `#ffffff` (White) |
| Accent (Login/Feedback) | `#ff005c` (Pink-Red) |
| Main Font | Poppins (home), Montserrat (feedback) |
 
---
 
## 🚀 Getting Started
 
No installation or dependencies required — this is a purely static website.
 
**1. Clone the repository:**
```bash
git clone https://github.com/moh-elshenawy/Hadras_Website.git
```
 
**2. Open in your browser:**
```bash
cd Hadras_Website
open index.html
```
 
Or simply double-click `index.html` to open it in your default browser.
 
---
 
## 📸 Pages Preview
 
### 🏠 Home Page
- Fixed navigation bar with logo and smooth scroll links
- Full-screen hero banner featuring *Avengers: Endgame*
- 15-movie grid with genre tags and interactive star ratings
- Coming Soon section and newsletter signup
### 💬 Feedback Page
- Floating label input fields for Name and Email
- Message textarea
- Animated bubble submit button
- Welcome panel with Hadras branding
### 🔐 Login Page
- Dark-themed login card
- Facebook and Google social login buttons
- Username/password form with focus styling
- Forgot password and Register links
---
 
## 🙋 Author
 
**Mohamed Elshenawy**
- GitHub: [@moh-elshenawy](https://github.com/moh-elshenawy)
- LinkedIn: [linkedin.com/in/mohamed--shenawy](https://www.linkedin.com/in/mohamed--shenawy/)
- Portfolio: [portfolioelsen.my.canva.site](https://portfolioelsen.my.canva.site/mohamed-elshenawy-portofolio)
---
 
## 📄 License
 
This project is open source and available for educational and portfolio purposes.
 
---
 
*Built with ❤️ as a front-end web design project*
