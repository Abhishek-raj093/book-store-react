# 📚 Books Store

A responsive book store landing page built with React, Vite, and Tailwind CSS. It includes a featured-book hero carousel, bestseller cards, dark mode, app-download links, testimonials, and an order popup.

![Books Store homepage](./public/Hero.png)

## ✨ Features

- Responsive layout for desktop and mobile devices
- Interactive hero section with selectable featured books
- Light and dark theme support
- Trending and top-book collections
- Star ratings and book information
- Order popup for purchase enquiries
- App Store and Google Play download sections
- Customer testimonials
- Scroll animations powered by AOS

## 🛠️ Tech Stack

- React 18
- Vite 5
- Tailwind CSS 3
- AOS
- React Icons
- React Slick
- Slick Carousel

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 📦 Installation

```bash
npm install
```

### 💻 Development

```bash
npm run dev
```

Open the local URL shown by Vite, usually `http://localhost:5173`.

### 🏗️ Production Build

```bash
npm run build
```

### 👀 Preview the Production Build

```bash
npm run preview
```

### 🔍 Lint

```bash
npm run lint
```

## 📁 Project Structure

```text
book-store/
├── public/
│   └── Hero.png
├── src/
│   ├── assets/
│   │   ├── books/
│   │   └── website/
│   ├── components/
│   │   ├── AppStore/
│   │   ├── Banner/
│   │   ├── BooksSlider/
│   │   ├── Footer/
│   │   ├── Hero/
│   │   ├── Navbar/
│   │   ├── OrderPopup/
│   │   ├── Services/
│   │   └── Testimonial/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── package.json
├── tailwind.config.js
└── vite.config.js
```

## 🎨 Customization

- Update colors and fonts in `tailwind.config.js`.
- Replace book images in `src/assets/books/`.
- Update site graphics in `src/assets/website/`.
- Edit book data and titles in the relevant components under `src/components/`.

## 📝 Notes

The current project uses local/static data and UI components. Order and download interactions are front-end demonstrations and are not connected to a payment or backend service.
