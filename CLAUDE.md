# Fyrr Store

Static creator storefront for Fyrr (gift cards & game top-ups), forked like-for-like from the Horcus store. Primary brand color: green `#74F994` (see `--brand` tokens in `:root`). No build step: edit `index.html` directly.

## Workflow

- After making any change, serve the site locally and open it in the browser so it can be reviewed:
  - Start the server if it isn't running: `cd ~/projects/fyrr-store && nohup python3 -m http.server 8643 >/dev/null 2>&1 & disown`
  - Then `open http://localhost:8643/`
- All styles live in the `<style>` block at the top of `index.html`. Match the existing design tokens (`--brand`, `--surface`, `--line`, `--ease-out`, etc.) instead of hardcoding colors. Brand-filled elements use dark text `#0A1F10`, not white — the green is too bright for white text.
- Images go in `assets/`. The hero banner is `assets/fyrr-hero.svg` (generated placeholder — swap when Fyrr provides real artwork). `assets/my-inventory.png` and the stream thumbnails are still Horcus's content, kept as placeholders.
