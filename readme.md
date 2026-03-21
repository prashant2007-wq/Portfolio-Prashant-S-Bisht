<<<<<<< HEAD
# 🌐 Portfolio — Prashant S. Bisht

A visually immersive personal portfolio website built with **Three.js**, **React**, and **TypeScript**, featuring real-time 3D graphics, custom GLSL shaders, and smooth animations — all bundled via Webpack and served with Express.

[![TypeScript](https://img.shields.io/badge/TypeScript-72%25-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Three.js](https://img.shields.io/badge/Three.js-r137-black?style=flat-square&logo=three.js)](https://threejs.org/)
[![React](https://img.shields.io/badge/React-17-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE.md)

---

## ✨ Features

- **3D Scene Rendering** — Powered by Three.js with custom GLSL vertex/fragment shaders
- **Smooth Animations** — GSAP and Framer Motion for fluid UI transitions
- **Camera Controls** — Interactive 3D navigation using `camera-controls`
- **Contact Form** — Server-side email delivery via Nodemailer + Express
- **Optimised Build** — Production-ready Webpack pipeline with code splitting and asset compression
- **Type-Safe** — End-to-end TypeScript across source, server, and loaders

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| 3D / Graphics | Three.js, GLSL (glslify) |
| UI / Animation | React 17, Framer Motion, GSAP |
| Language | TypeScript 4, Babel |
| Bundler | Webpack 5 |
| Server | Node.js, Express |
| Email | Nodemailer |
| Styling | CSS Modules, MiniCssExtractPlugin |

---

## 📁 Project Structure

```
Portfolio-Prashant-S-Bisht/
├── bundler/          # Webpack config (dev + prod)
├── server/           # Express server & email handler
├── src/              # Application source (TS, React, GLSL)
│   ├── components/   # React UI components
│   ├── experience/   # Three.js scene & shaders
│   └── ...
├── static/           # Public assets (images, fonts, models)
├── .babelrc          # Babel config
├── .prettierrc       # Code formatting rules
├── buildspec.yaml    # CI/CD build spec
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v16 or higher
- **npm** v8 or higher

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/prashant2007-wq/Portfolio-Prashant-S-Bisht.git

# 2. Navigate into the project directory
cd Portfolio-Prashant-S-Bisht

# 3. Install dependencies
npm install
```

### Development

Start the Webpack dev server with hot module replacement:

```bash
npm run dev
```

The app will be available at `http://localhost:<auto-detected-port>`.

### Production Build

Compile and optimise assets for production:

```bash
npm run build
```

Output is placed in the `/dist` directory.

### Running the Server

Serve the built portfolio with the Express server:

```bash
npm start
```

---

## 📬 Contact Form

The portfolio includes a working contact form. The Express server uses **Nodemailer** to forward messages. Before deploying, set the following environment variables (or configure them in `server/index.ts`):

```env
EMAIL_USER=your-email@example.com
EMAIL_PASS=your-email-password
```

---

## 🏗️ Build & Deploy

A `buildspec.yaml` is included for AWS CodeBuild (or similar CI/CD pipelines). The pipeline runs `npm install` → `npm run build` → deploys static output.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE.md](LICENSE.md) file for details.

---

## 🙋‍♂️ Author

**Prashant S. Bisht**

- GitHub: [@prashant2007-wq](https://github.com/prashant2007-wq)

---

> *Built with passion, pixels, and a fair bit of linear algebra.* 🎯
=======

>>>>>>> 03ad8f41403d826ce0730ac9f1b9e9e39ef01440
