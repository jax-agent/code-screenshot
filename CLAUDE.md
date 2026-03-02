# code-screenshot — Carbon.now.sh alternative

Build a beautiful code screenshot tool. Pure HTML/CSS/JS, no backend. Single index.html file.

## What Carbon.now.sh does
- Paste code → get a beautiful screenshot with syntax highlighting
- Choose theme (dark, light, monokai, github, nord, etc.)
- Choose language (JS, Python, Go, Rust, etc.)
- Choose font (Fira Code, JetBrains Mono, etc.)
- Background gradient or solid color
- Window chrome toggle (macOS dots or none)
- Copy to clipboard as image, or download PNG

## Stack
- Prism.js for syntax highlighting (CDN)
- html2canvas for screenshot capture (CDN)
- No build step, no npm, just CDN scripts

## Design
- Dark background (#0a0a0a)
- Red accent (#ff2d2d)
- Clean minimal UI
- The code window should look like a real macOS/terminal window with the three dots
- Background: several gradient presets to choose from (dawn, dusk, pampas, gunmetal, etc.)

## Build: single index.html
Everything in one file. No separate CSS or JS files.

## Quality
- The screenshot output must look BEAUTIFUL — this is the whole point
- Copy button copies to clipboard as image
- Export downloads as PNG
- Works entirely in the browser
