# 🐧 Linux — Interactive System Overview

> A single-page, futuristic **“system interface”** that explains what Linux is and how it works — from the hardware, up through the kernel, to the apps you run. Built to be understood by beginners, but detailed enough to stay technically honest.

Everything lives in **one self-contained HTML file** — no build step, no frameworks, no dependencies to install.

---

## ✨ What's inside

A visual, scrollable explainer with a dark “command-center” UI:

- **What is Linux?** — clears up the kernel vs. operating system vs. distribution confusion (yes, Linux *is* an OS).
- **Architecture** — an interactive 4-layer stack: **User Space → System Call Interface → Kernel → Hardware**. Tap any layer to inspect it.
- **Kernel subsystems** — scheduler, memory management, VFS, device drivers, network stack, IPC.
- **Boot sequence** — an animated UEFI → GRUB → Kernel → systemd → login walkthrough.
- **Filesystem** — tap any directory (`/`, `/etc`, `/proc`…) to see what it holds, with real `virtual` vs `real` labels.
- **Learning roadmap** — six stages from *“open a terminal”* to *namespaces & cgroups*, with per-topic progress saved in your browser.

### Interactive bits
- Live **particle-network** background (reacts to your mouse)
- Boot-up **intro sequence** + HUD status bar with live clock / uptime
- A **mini terminal** you can click commands in (`ls`, `pwd`, `uname -o`, …)
- A **reactor-core** kernel animation, glitch title, HUD corner frames, card tilt, scanlines

---

## 🚀 Quick start

### Option 1 — just open it
Double-click `index.html`. That's it. It runs fully offline (only web fonts load from Google Fonts).

### Option 2 — serve it locally
```bash
# from the repo folder
python3 -m http.server 8000
# then open http://localhost:8000
```

---

## 🌐 Deploy with GitHub Pages

1. Make sure the main file is named **`index.html`** (rename it if needed).
2. Push it to the `main` branch of this repo.
3. Go to **Settings → Pages**.
4. Under **Source**, choose `Deploy from a branch` → **`main`** / **`/ (root)`** → **Save**.
5. Your live page appears at:
   ```
   https://<your-username>.github.io/linux/
   ```

> Tip: add that URL to the repo's **About** section and to the badge/line below.

**Live demo:** _add your GitHub Pages link here_

---

## 🗂️ Project structure

```
linux/
├── index.html     # the entire app — HTML + CSS + JS in one file
└── README.md
```

---

## 🧰 Tech

- **HTML5 / CSS3 / vanilla JavaScript** — zero frameworks
- **Canvas 2D** for the particle network
- **CSS animations + SVG** for the reactor core, fog, and transitions
- **Google Fonts** — Space Grotesk, Inter, JetBrains Mono
- **`localStorage`** — remembers your roadmap progress (per browser)

No bundler, no `npm install`, no runtime.

---

## ♿ Accessibility & performance

- Fully **responsive** — works on desktop and mobile.
- Respects **`prefers-reduced-motion`** — animations, the boot intro, and the particle background switch off automatically for users who prefer less motion.
- The particle count **scales to screen size**, and the animation **pauses when the tab is hidden**.

---

## 🎨 Customizing

Most of the look is driven by CSS variables at the top of the `<style>` block:

```css
:root{
  --cyan:#35E6F6;
  --violet:#9A86FF;
  --amber:#FFB454;
  /* ...backgrounds, strokes, text colors... */
}
```

Change those to re-theme the whole page. The learning-roadmap content lives in the `stages` array inside the `<script>` — edit it to add your own topics.

---

## 📄 License

Released under the **MIT License** — free to use, change, and share.

---

Made as a fun, visual way to explain Linux. ⭐ the repo if it helped!
