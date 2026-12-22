# ApnoAI Internship Task 2 — React Profile Card

A modern, responsive glassmorphism developer profile card built as a **single-file React 18 application** with zero build tools (`index.html`), styled with Tailwind CSS (CDN), and ready for static deployment on Vercel.

## Preview

> **Screenshot Placeholder:** Replace this block with a screenshot after running the app (for example, `![Profile Card Screenshot](./assets/screenshot.png)`).

## Live Links

- **GitHub Profile:** https://github.com/Nithu85
- **LinkedIn Profile:** https://www.linkedin.com/in/nitharsan-s-g-a31415338/
- **GitHub Repository:** `https://github.com/Nithu85/apnoai-task-2-nitharsan` *(update after pushing)*
- **Live Vercel Deployment:** `https://apnoai-task-2-nitharsan.vercel.app` *(update after deploying)*

## Technologies Used

- **HTML5** — semantic document structure (`main`, `article`, `header`, `section`, `nav`, `footer`)
- **CSS3** — backdrop blur, dot-grid background pattern, heart-pop keyframe animation, reduced-motion support
- **React 18 (CDN)** — reusable functional components and Hooks (`useState`)
- **ReactDOM 18 (CDN)** — rendering with `ReactDOM.createRoot`
- **Babel Standalone (CDN)** — JSX compilation directly in the browser
- **Tailwind CSS (CDN)** — responsive layout, glassmorphism surfaces, and theme styling
- **JavaScript (ES6+)** — destructuring, arrow functions, array `.map()`, conditional rendering

## Features

- Reusable `ProfileCard` component driven dynamically by **props** (`name`, `role`, `bio`, `skills`, `avatar`, `github`, `linkedin`, optional `portfolio`, and optional education props)
- Working **Dark / Light Mode Toggle** powered by `useState(false)` that switches background gradients, card surfaces, text contrast, and icons
- **Interactive Like Counter (Bonus)** powered by `useState` with toggle like/unlike (`0 ↔ 1`), heart fill transition, and pop animation
- Profile photo section (`./assets/profile.jpg`) with automatic initials fallback (`NS`) if the image is missing
- Clean technical skill badges (`Java`, `React`, `Flutter`) and academic details card
- Accessible focus rings, ARIA labels, and responsive design for desktop, tablet, and mobile
- Zero `npm`, `Vite`, `Webpack`, or build step required

## Project Structure

```text
apnoai-task-2-nitharsan/
│
├── index.html          # Complete React 18 + Tailwind CSS app
├── README.md           # Project documentation
└── assets/
    └── profile.jpg     # Placeholder monogram avatar (replace with your photo)
```

## How to Run Locally

1. Download or clone this repository.
2. Open `index.html` directly in Google Chrome (double-click the file).
3. Ensure you have an internet connection so the CDN scripts (React 18, ReactDOM, Babel, Tailwind CSS, and Google Fonts) can load.

No terminal commands, `node_modules`, or build steps are needed.

## Personalizing Your Profile

1. **Profile Photo:** Replace `assets/profile.jpg` with your own square portrait photo (keeping the filename `profile.jpg`).
2. **Social Links:** Your real GitHub and LinkedIn URLs are already configured in `profileData` inside `index.html`:
   - `github`: `https://github.com/Nithu85`
   - `linkedin`: `https://www.linkedin.com/in/nitharsan-s-g-a31415338/`
   - Optional `portfolio`: omitted since you don't have one yet (add `portfolio: 'https://...'` anytime to display a third button automatically).

## React Concepts Demonstrated

- **Functional Components:** `App` and reusable `ProfileCard`
- **Props:** Passing profile data and theme handlers from `App` to `ProfileCard`
- **State (`useState`):**
  - `isDark` / `setIsDark` controls the dark/light mode theme across the page and card
  - `likes` / `setLikes` and `isLiked` / `setIsLiked` power the interactive toggle like counter
  - `imageError` / `setImageError` gracefully switches to initials if `profile.jpg` cannot be loaded
- **Conditional Rendering:** Switching between `<SunIcon />` and `<MoonIcon />`, filled vs. outline heart, and photo vs. initials fallback
- **List Rendering:** Rendering skills and social links with `.map()` and stable `key` props
- **Event Handling:** `onClick` handlers for theme switching and like/unlike toggling

## Vercel Static Deployment

Because `index.html` sits at the repository root with no build step:

1. Push this folder to GitHub.
2. Import the repository in [Vercel](https://vercel.com/new).
3. Keep Framework Preset as **Other** with empty Build Command and Output Directory `.` (root).
4. Click **Deploy**.

---

Designed & Built by **Nitharsan SG**
