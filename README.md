# 📊 Digiledger

Digiledger is a modern, responsive landing page and dashboard web application built with React, Vite, Tailwind CSS, and Framer Motion. It features a polished design, smooth page transitions, robust theme customization (Dark/Light mode), and component-level layouts optimized for multiple devices.

---

## ✨ Features

- **Responsive Design**: Fluid and optimized layout matching exact specifications across desktop, tablet, and mobile screens.
- **Dynamic Theme Switching**: Seamless dark and light mode support using modern CSS variables integrated with Tailwind CSS.
- **Fluid Animations**: Smooth page elements, hover states, scroll reveals, and responsive drawer transitions powered by **Framer Motion**.
- **Interactive UI**: Custom components including interactive buttons, hamburgers, stats trackers, feature grids, and showcase displays.
- **Production Ready**: Zero linting issues, fast build speeds, and optimized bundle output via Vite.

---

## 🛠️ Tech Stack

- **Framework**: [React 19](https://react.dev/)
- **Bundler & Build Tool**: [Vite 8](https://vite.dev/)
- **Styling**: [Tailwind CSS v3](https://tailwindcss.com/) & Vanilla CSS
- **Animation**: [Framer Motion](https://www.framer.com/motion/)
- **Components & Icons**: [Material UI (MUI)](https://mui.com/)
- **Interactions**: [Hamburger React](https://hamburger-react.netlify.app/)

---

## 🚀 Getting Started

### 📋 Prerequisites

Make sure you have Node.js (v18+) and npm installed on your machine.

### ⚙️ Installation

1. Navigate to the project directory:
   ```bash
   cd Digiledger-main
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### 💻 Development

Start the local development server:
```bash
npm run dev
```
The application will run locally at [http://localhost:5173/](http://localhost:5173/).

### 🏗️ Build

Build the optimized production assets:
```bash
npm run build
```
The output files will be generated in the `dist` directory.

### 🧹 Linting

Check and fix linting/code-style issues:
```bash
npm run lint
```

---

## 📐 Design & Layout Specifications

This project implements pixel-perfect sections matching the following specifications:

| Section | Target Dimension / Details |
| :--- | :--- |
| **Navbar** | `1920px` width fit $\times$ `95px` height |
| **Hero Section** | `1320px` $\times$ `695px` (Text: `500px` fill; Image: `820px` $\times$ `687px`) |
| **Stats** | `1320px` $\times$ `239px` (Content: `1220px` fill $\times$ `139px` fill) |
| **Big Card Section** | `1320px` width $\times$ dynamic height (Title: `728px` $\times$ `120px`) |
| **Key Features** | `1320px` $\times$ `789px` |
| **Showcase 1** | `1320px` $\times$ `642px` (Image: `708px` $\times$ `434px`) |
| **Showcase 2** | `1302px` $\times$ `767px` (Image: `702px` $\times$ `787px`) |
| **CTA** | `1320px` $\times$ `261px` |
| **Footer** | `1320px` $\times$ `367px` |

---

## 📂 Project Structure

```
Digiledger-main/
├── public/                 # Static assets (favicons, svgs)
├── src/
│   ├── assets/             # Images, mockups, and arrow vectors
│   ├── components/         # Reusable UI elements (Button, FeatureCard, Navbar, Footer)
│   ├── pages/              # Page layouts (Dashboard.jsx)
│   ├── App.jsx             # Main App element
│   ├── index.css           # Core stylesheet (Theme tokens & custom classes)
│   └── main.jsx            # Application entrypoint
├── eslint.config.js        # ESLint configuration
├── tailwind.config.js      # Tailwind configuration
└── package.json            # Dependencies and scripts
```
