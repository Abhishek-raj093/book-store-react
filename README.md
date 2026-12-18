# 📚 Books Store

<p align="center">
<img src="public/Hero.png" alt="Books Store screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />
  <img src="https://img.shields.io/badge/-ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />

</div>

---

# 📚 Books Store

## 📖 Overview

Books Store is a responsive, browser-based book shopping landing page built with React, Vite, and Tailwind CSS. It provides a polished storefront experience with featured books, bestselling collections, customer testimonials, app-download information, and an order popup.

Users can browse the featured-book carousel, switch between highlighted titles, explore trending books and top-book cards, switch between light and dark themes, and open an order form. The interface is fully client-side and uses local React state and static assets.

The project does not require a backend or external API. The book images and website graphics are stored locally in `src/assets`, and page transitions are enhanced with AOS animations.

## ✨ Features

- Browse featured and trending books
- Switch between highlighted books in the hero section
- View top-book cards with ratings and authors
- Play, pause, or control animations with the interface
- Open an order popup from navigation or book cards
- Switch between light and dark themes
- View app-store and Google Play download links
- Browse customer testimonials
- Responsive desktop and mobile layout
- Scroll animations powered by AOS

## 🛠️ Tech Stack

- React 18
- Vite 5
- Tailwind CSS 3
- AOS
- React Icons
- React Slick
- Slick Carousel
- ESLint

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 📦 Installation

```bash
npm install
```

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

### 🏗️ Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### 👀 Preview the Production Build

```bash
npm run preview
```

### 🧹 Run Lint Checks

```bash
npm run lint
```

## 🔗 Available Sections

| Section | Description |
| --- | --- |
| `Home` | Displays the featured-book hero carousel |
| `Best Seller` | Scrolls to the trending book collection |
| `Quick Links` | Provides links for trending books, best sellers, and authors |
| `Order Popup` | Opens the front-end order form |

## 📁 Project Structure

```text
book-store/
├── public/
│   └── Hero.png
├── src/
│   ├── assets/
│   │   ├── books/          # Book cover images
│   │   ├── website/        # Logos, banners, and interface graphics
│   │   └── pdf/            # PDF resources
│   ├── components/
│   │   ├── AppStore/       # App download section
│   │   ├── Banner/         # Library feature banner
│   │   ├── BooksSlider/    # Top-book collection
│   │   ├── Footer/         # Footer content
│   │   ├── Hero/           # Featured-book carousel
│   │   ├── Navbar/         # Navigation and dark mode
│   │   ├── OrderPopup/     # Order form popup
│   │   ├── Services/       # Trending and bestseller cards
│   │   └── Testimonial/    # Customer testimonials
│   ├── App.jsx             # Application layout
│   ├── index.css           # Tailwind and global styles
│   └── main.jsx            # React application entry point
├── index.html
├── package.json
├── tailwind.config.js
└── vite.config.js
```

## 🎨 Customization

- Update colors and fonts in `tailwind.config.js`.
- Replace book covers in `src/assets/books/`.
- Replace logos and banners in `src/assets/website/`.
- Edit featured-book data in `src/components/Hero/Hero.jsx`.
- Edit trending books in `src/components/Services/Services.jsx`.
- Edit the top-book collection in `src/components/BooksSlider/Books.jsx`.
- Update testimonial content in `src/components/Testimonial/Testimonial.jsx`.

## 📝 Development Notes

- Application state is managed with React hooks and stays entirely in the browser.
- Dark mode is controlled through the Tailwind `class` strategy.
- Scroll and entrance animations are initialized by AOS in `App.jsx`.
- Order and app-download interactions are front-end demonstrations; no backend or payment service is currently configured.
