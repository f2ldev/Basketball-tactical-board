# 🏀 Tactic Board — Basketball

[🇧🇷 Português](README.md) · **🇺🇸 English**

A basketball tactic board that runs 100% in the browser. Position both teams and the ball, drag the pieces across the court, record frames and play back the animated play — all in a single HTML file, with no install, no server and no internet.

![Tactic board demo in action](example/example.gif)

---

## ✨ Features

- **5 players per team + 1 ball** — fixed limits, just like real 5×5 basketball.
- **Free dragging** — move any piece with the **mouse** or with **touch** (mobile). On a phone, just hold your finger on the piece, slide and drop it wherever you want.
- **Play recording** — position the pieces and record a frame; move them again, record another. The play is built frame by frame.
- **Animated playback** — on play, the pieces move smoothly from one frame to the next via **linear interpolation**.
- **Speed control** (0.5× to 2×) and **loop repeat**.
- **Timeline** with seek and a list of frames (clickable and removable).
- **Court with realistic markings** — 3-point line (with the straight corner segments + arc centered on the basket), proportional key, free-throw circles, backboard and rim.
- **Responsive** — collapsible side menu and a record button next to the court, designed for mobile use.
- **Bilingual (PT/EN)** — language toggle in the header; defaults to the browser's language.

---

## 🛠️ Tech

- **HTML + CSS + JavaScript (Vanilla)** — no frameworks.
- **Court drawn in SVG** — elements generated dynamically via `createElementNS`.
- **Single file** (`prancheta-basquete.html`) — all CSS and JS are embedded.
- **Zero external dependencies** — works **offline**, with no network calls.

---

## ▶️ How to use

No build, npm or server needed. Just:

1. Download the `prancheta-basquete.html` file.
2. Open it in the browser (double-click on desktop).

And it's ready to use.

---

## 🧩 Technical challenges faced

The parts that took the most work — and how they were solved:

- **Court geometry in SVG (3-point line):** the first version was a pure arc from one baseline to the other, looking like a futsal box. The real version required rebuilding the official 3-point line: two **straight corner segments** that turn into an **arc centered on the basket**, computing where the straight meets the arc with `√(r² − dy²)` and drawing the two mirrored halves with the correct `sweep-flag`.

- **Scroll bug with many frames (flexbox):** with 50+ recorded frames, the container's `justify-content: center` clipped the top of the scrollable area — you could scroll down, but not back up to the court. Fixed with `justify-content: safe center` (centers when it fits, aligns to the top when it overflows) and capping the height of the frame list, which now scrolls inside its own box.

- **Touch dragging on mobile:** dragging a piece on a phone scrolled/zoomed the page along with it. The fix was calling `preventDefault()` on `touchmove` **only while** a piece is being dragged, keeping the gesture fluid without breaking normal navigation.

- **Court proportions:** the key was wider than it was long (inverted from the real one); adjusted to the correct proportion (longer than wide).

- **Domain rules:** enforcing the limits of 5 players per team and 1 ball, with feedback to the user when trying to exceed them.

---

## 🚧 Future improvements

- **📱 Turn it into a mobile app:** evolve from a web page into an installable app (Android/iOS) — starting as a PWA and later a native app. **Vision:** become the go-to tool for coaches to build, save and share plays right from the sideline.
- **Persist plays:** save/export plays (localStorage or file) to reopen and take them to games.
- **Optimize rendering:** today the pieces are recreated on every move; it could update only the position of the dragged piece.
- **Embed the font:** include the typography in the file itself for an identical look on any device, keeping the project offline.

---

Made with vanilla JavaScript. 🏀
