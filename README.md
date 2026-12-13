# Periodic_Table — Periodic Playground ⚛️

An interactive, animated 3D periodic table for learning chemistry the fun way.
All 118 elements appear as candy-colored tiles: hover to peek, click to watch the atom spin, and switch to 3D to send the whole table flying.

## Technologies Used

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,github&perline=4" />
</p>

Built with plain HTML, CSS, JavaScript and Canvas. No frameworks, no build step, no dependencies.

## ✨ Features

- **4 morphing 3D views**: Table, Sphere, Helix and Cube. Drag to spin; use `+` / `−` / `⟲` to zoom and reset
- **Color modes**: color tiles by Family, State (solid / liquid / gas) or Weight
- **Element card**: click a tile to open a flipping card with:
  - a spinning 3D atom model (tap it to zap the electrons)
  - protons, neutrons and electrons
  - electron shells and electron configuration
  - a real-life example for every element
  - **Say it**: hear the element's name spoken aloud
- **Find it! quiz**: a guessing game with hints, streaks and confetti
- **Search**: by name, symbol, atomic number or use (try `gold`, `Fe`, `26` or `battery`)
- **Surprise me**: jump to a random element
- **Learn panels**: how to read a tile, plus "Try this" challenges
- **Accessible**: keyboard navigation (`Tab`/`Enter` on tiles, `←`/`→` in the card, `Esc` to close), and it respects the "reduce motion" setting
- **Responsive**: works on desktop, tablet and phone

## 🚀 How to Run

Open `periodic_table/index.html` in any modern browser (Chrome, Edge, Firefox or Safari).

Or serve it locally:

```bash
cd periodic_table
python3 -m http.server
# then visit http://localhost:8000
```

It can also be hosted for free on **GitHub Pages** (Settings → Pages).

## 🗂️ Project Structure

```text
Periodic_Table/
├── README.md
└── periodic_table/
    ├── index.html        # Page layout: header, toolbar, 3D stage, learn panels, element card
    ├── README.md
    ├── css/
    │   └── styles.css    # Colors, tiles, 3D transforms, animations, responsive layout
    └── js/
        ├── data.js       # All 118 elements, plus family and state descriptions
        └── app.js        # 3D layouts, drag & zoom, legend, atom canvas, quiz, effects
```

## ✏️ Customizing

- **Element content**: edit `js/data.js`. Each element is one line in the format `Symbol|Name|Mass|Emoji|Example`.
- **Colors**: change the candy palette in the `:root` block at the top of `css/styles.css`.

Fonts load from Google Fonts. When you're offline, the page falls back to system fonts.
