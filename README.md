# greenprint notes

Medical study notes built with the **Greenprint** design system, published as plain
static HTML. Same palette, same block vocabulary and same rules as the A4 PDF notes —
just rendered for a screen instead of paper.

- `index.html` — the note index (generated; do not hand-edit)
- `notes/<slug>.html` — one self-contained note per file (inline CSS, inline logo,
  no JavaScript, no external requests)
- `notes.json` — machine-readable mirror of the index

## Viewing it

Served from the build machine by `python3 -m http.server` on `127.0.0.1:8791` and
published through a Cloudflare tunnel (`greenprint-tunnel.service`). Open the tunnel URL
from `journalctl --user -u greenprint-tunnel -n 50`.

Note: the quick-tunnel URL changes whenever the tunnel restarts. To pin it to a domain,
create a named tunnel once (`cloudflared tunnel login`, `cloudflared tunnel create
greenprint`, map `notes.<your-domain>` to `http://127.0.0.1:8791`) and swap the service
command.

## Adding a note

Notes are generated, not typed by hand. On the build machine:

```bash
cd ~/.hermes/skills/note-taking/greenprint-web
python3 my_note.py            # writes into the site's notes/ folder
python3 scripts/build_index.py ~/github/greenprint-notes "greenprint notes"
```

Then commit and push — and copy the new file into the served directory, or serve this
repo directory directly.

## Design rules (non-negotiable)

- Palette: `#3B4953` slate structure · `#5A7863` sage subheads · `#90AB8B` muted borders
  · `#EBF4DD` pale panels · `#E73F1E` red warning · `#FB6C00` orange key number
  · `#F9B637` amber high-yield · `#FFDD9C` peach box background.
- Colour has a job, it is not decoration. If everything is coloured, nothing is.
- Chapter first, components second: flowing prose, tables only for real comparison.
- One idea per paragraph; explain *why*, not just *what*.
- The same file prints correctly to A4 from any browser with background graphics on.
