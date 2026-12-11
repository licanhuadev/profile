# Canhua Li — Profile

Personal profile site for Canhua Li, a senior software engineer who builds enterprise AI agents and the evaluation tooling that proves they work.

**Live site:** https://licanhuadev.github.io/profile/

## What's on the page

- **Level select:** a game-style island map of shipped work, newest first. It includes AI-made YouTube channels, the Workforce Insights and Employee Self-Service Copilot agents, Viva Goals, Adaptive Cards, WSL, React Native for Windows, WinUI, and earlier roles. You can filter it by skill and language.
- **Impact at a glance:** key measured results from the Copilot, Agents & Platform team at Microsoft.
- **Selected work:** short write-ups of what was built and what changed because of it.
- **Now:** MyNewWish LLC and its projects.
- **Experience, Skills, and Contact.**

## Tech

- Plain HTML and CSS, with a small inline script for the map trail and filters. There is no framework and no build step.
- The page is responsive (3, 2, or 1 islands per row) and supports dark mode through `prefers-color-scheme`.
- It's hosted on GitHub Pages from the `main` branch root.

## Run locally

```sh
python -m http.server 8765
```

Then open http://localhost:8765.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page content, plus the map script at the bottom |
| `styles.css` | All styles, including the island map |

## Links

- LinkedIn: https://www.linkedin.com/in/licanhua
- GitHub: https://github.com/licanhuadev · https://github.com/licanhua
- MyNewWish: https://github.com/MyNewWish
