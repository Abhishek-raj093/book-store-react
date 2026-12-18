# 🚀 Books Store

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

## 📖 Overview

> **Books Store** is a modern, responsive book shopping landing page with featured collections, bestseller cards, dark mode, and an interactive order popup.

Built with **React 18**, **Vite 5**, and **Tailwind CSS 3**, the application provides a polished storefront experience entirely on the client. It uses local images, static book data, and React state without requiring a backend, authentication, or external API.

### 🔍 What You Can Do

| Feature | Details |
| :--- | :--- |
| **Featured Books** | Browse and switch between highlighted book titles |
| **Bestseller Collection** | Explore trending books and top-book cards |
| **Book Details** | View titles, authors, descriptions, and star ratings |
| **Dark Mode** | Switch seamlessly between light and dark themes |
| **Order Popup** | Open a purchase form from the navigation or book cards |
| **App Downloads** | Discover App Store and Google Play download links |

### 🧭 How It Works

The home page presents a responsive hero section with a featured book carousel. Selecting a thumbnail updates the displayed cover, title, author, and description.

The page also includes trending book cards, a top-books collection, a library feature section, app-download information, customer testimonials, and a footer. React hooks manage the highlighted book and order-popup state, while AOS adds entrance animations.

## ✨ Features

- Browse featured and trending books
- Switch highlighted books in the hero section
- View book titles, authors, descriptions, and ratings
- Switch between light and dark themes
- Open an order popup from navigation or book cards
- Browse the top-books collection
- View App Store and Google Play sections
- Browse customer testimonials
- Responsive desktop and mobile layout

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
| :--- | :--- |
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
│   │   ├── books/
│   │   ├── website/
│   │   └── pdf/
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

## 📝 Development Notes

- Featured and top-book data is managed directly in React components.
- Dark mode follows the Tailwind `class` strategy defined in `tailwind.config.js`.
- AOS initializes page entrance animations in `App.jsx`.
- React Slick and Slick Carousel support carousel-style UI components.
- Order and app-download interactions are front-end demonstrations; no backend or payment service is currently configured.

## 📄 License

No license has been specified for this project.
