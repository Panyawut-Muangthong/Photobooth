# 📸 LensBooth — Interactive Web Photobooth

> **Live Demo:** [https://photobooth-kntf.onrender.com](https://photobooth-kntf.onrender.com)

A modern, customizable web photobooth built with **React, TypeScript, and Tailwind CSS**—allowing users to capture or upload photos, style classic photo strips with procedural film filters, and collaborate in real time via **PeerJS (WebRTC)**.

---

## ✨ Key Features
- **4 Classic Layouts:** Korean 4-Cut (`인생네컷`), Vintage 3-Cut, 2×2 Grid Collage, and Instant Polaroid.
- **Live Camera & Photo Tray:** Capture directly from webcam with countdown & sound effects, or upload/reuse photos from session history (`sessionStorage`).
- **Custom Styling & Procedural Filters:** 7+ filter presets (`vintage-grain`, `tokyo-pastel`, `cyber-pink`, `nostalgia-sepia`, `bw`, etc.) with procedural canvas film grain, adjustable frame colors, border textures, gap/padding, custom captions, date stamps, and stickers.
- **Slot Adjustment:** Pan, zoom, rotate, and flip individual photo slots.
- **High-Resolution Canvas Export:** Renders the final strip onto an HTML5 `<canvas>` for instant download.
- **P2P Room Sync (PeerJS):** Share a room link to sync photobooth sessions peer-to-peer without a heavy media backend.

---

## 🛠️ Tech Stack
- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS
- **Real-Time P2P:** PeerJS (WebRTC data channels)
- **UI & Effects:** Lucide React, Canvas Confetti, HTML5 Canvas API

---

## 🚀 Run Locally
```bash
git clone https://github.com/Panyawut-Muangthong/Photobooth.git
cd Photobooth
npm install
npm run dev
```
