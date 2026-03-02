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

## UPGRADE: Add Supabase Auth + Data Persistence

## Supabase Config (embed in each tool)
- URL: https://grxvqkaokerjrsklqubr.supabase.co
- Anon Key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImdyeHZxa2Fva2VyanJza2xxdWJyIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzI0Mzg4OTAsImV4cCI6MjA4ODAxNDg5MH0.UYg_98cYSfxV9egaoDyuM1LIntTn_qzEvBm5xUUVw6A
- SDK: Load from CDN: https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/dist/umd/supabase.min.js

## Auth Features Required
- Sign up with email + password (auto-confirmed, no email verification)
- Sign in with email + password
- Sign out
- Show user email in top bar when logged in
- Show Sign In / Sign Up buttons when logged out
- Auth modal/form: inline in a modal, not a separate page

## Data Features Per Tool

### code-screenshot (table: snippets)
- Save snippet: title, code, language, theme, background, font_size
- My Snippets page: list user's saved snippets, click to load
- Share: public snippets get a shareable URL (/?id=uuid)
- Browse: gallery of recent public snippets

### color-palettes (table: palettes) 
- Save palette: name, colors (JSON array of hex strings)
- My Palettes: list user's saved palettes, click to load
- Community: browse recent public palettes, click to fork
- Share: /?id=uuid loads a specific palette

### writing-grader (table: documents)
- Save document: title, content, grade_level, word_count
- My Documents: list saved docs, click to load
- Auto-save after 3 seconds of no typing

### type-scale (table: scales)
- Save scale: name, base_size, ratio, font_family
- My Scales: list saved scales
- Share: /?id=uuid loads a specific scale
- Browse: recent public scales

## Implementation Notes
- Add supabase-js CDN script tag
- Initialize: const supabase = window.supabase.createClient(URL, ANON_KEY)
- Auth UI: modal with email/password sign up + sign in tabs
- Top bar: show user email when logged in, "Sign In" button when not
- All save operations require auth (check supabase.auth.getUser())
- Load from URL: check ?id= param on page load → fetch from Supabase
- Keep ALL existing functionality — just ADD auth + save/load on top
- Dark theme, red accent (#ff2d2d) for all UI elements
