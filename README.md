# Follow.art — Immersive Scroll Experience
<img width="1920" height="1080" alt="Screenshot (239)" src="https://github.com/user-attachments/assets/a12fb3be-d3c1-436f-8d25-24b34e6c9cec" />

An experimental Next.js application showcasing high-end web typography and immersive scroll-driven animations. This project leverages **GSAP** and **Lenis** to create a seamless, cinematic storytelling experience through code.

---

## ✨ Features

- **Smooth Scroll**: Powered by [Lenis](https://github.com/darkroomengineering/lenis) for a luxurious, physics-based scrolling feel.
- **Dynamic Transforms**: Sections rotate and reveal themselves as you scroll, creating a sense of three-dimensional space.
- **GSAP ScrollTrigger**: Sophisticated pinning and scrub animations that synchronize visual elements with scroll progress.
- **Responsive Design**: Tailored layouts for both desktop and mobile using fluid typography and CSS Grid/Flexbox.
- **Modern Typography**: High-impact headings using *Newsflash BB* and readable body text with *DM Sans*.

---

## 🛠️ Tech Stack

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=white)
![Lenis](https://img.shields.io/badge/Lenis-black?style=for-the-badge)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

---

## 📐 Project Structure

```bash
followart-scroll-animation/
├── public/              # Static assets (images, etc.)
├── src/
│   └── app/
│       ├── globals.css  # Core styling & design system
│       ├── layout.js    # Root layout configuration
│       └── page.js      # Main animation logic & content
├── package.json         # Dependencies & scripts
└── README.md            # You are here!
```

---

## 🎬 Animation Logic

The project utilizes a specific animation pattern in `src/app/page.js`:

1.  **Container Rotation**: Each section starts with a 30-degree rotation (`transform: rotate(30deg)`) and animates to 0 as it enters the viewport.
2.  **Pinning Mechanism**: Sections are pinned using `ScrollTrigger.create({ pin: true })`, allowing the next section to stack or slide over it seamlessly.
3.  **Smooth Sync**: The GSAP ticker is synced with Lenis to ensure frame-perfect animation updates during scrolling.

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18.x or later
- npm, yarn, or pnpm

### Installation

1. Clone the repository:
   ```bash
   git clone [your-repo-url]
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) to view the project.

---

## 🎨 Customization

### Changing Colors
Colors are defined in `src/app/globals.css` using CSS Variables:
```css
:root {
  --base-100: #f4793a; /* Section 1 Background */
  --base-200: #9c9c9c; /* Section 2 Background */
  /* ... */
}
```

### Adjusting Animations
Modify the `scrollTrigger` parameters in `src/app/page.js` to change the start/end points or the ease of the rotation.

---

## 📄 License

This project is open-source and available for educational purposes.
