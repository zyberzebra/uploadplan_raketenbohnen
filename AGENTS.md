# Agents

## Commands

- Serve locally: `python3 -m http.server 8000` in project root
- Open in browser: `open http://localhost:8000/rbtv_wochenplan\ \(5\).html`

## Project Structure

- `rbtv_wochenplan (5).html` – main schedule page
- `asta/` – ASTA design system files (css, js, fonts)
- `README.md` – documentation
- `AGENTS.md` – this file
- `LICENSE` – MIT license

## Conventions

- Keep monospace grid layout using ASTA's design tokens
- Use ASTA theme system (`data-theme`, `.theme-toggle`) for dark/light mode
- Box-drawing aesthetic is achieved via CSS borders on tables, not unicode chars
- All user-facing text in German
- Fetch data from `api.rocketbeans.tv` endpoints
