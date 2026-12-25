# Alokit MBR deck (Apr–Dec 2026)

Interactive monthly business review — open in any browser. 

Current URL- https://abhishek-gitman.github.io/alokit-mbr-deck/ 

**Live site:** after GitHub Pages is enabled, use  
`https://<your-github-username>.github.io/alokit-mbr-deck/`

## Update the live deck

> **Do not run `update-from-build.sh` yet.** On 25 Dec 2026 `index.html` was corrected directly (all months refreshed from Zoho to 24 Dec, October Sarv fix, month-aware commentary). `build_interactive_mbr.py` does not have these changes, so a rebuild would overwrite them.

1. Rebuild locally: `python3 ~/Downloads/build_interactive_mbr.py`
2. Copy: `cp ~/Downloads/alokit-mbr-apr-sep-2026-presentation.html index.html`
3. Commit and push to `main`

GitHub Pages serves `index.html` from this repo on each push (usually within 1–2 minutes).
