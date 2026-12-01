# Running Synthetic Data Generator

`tools/synthetic-data/` requires no build step and no `npm install`. Keep `index.html`, `d3-primitives.js`, and `generators.js` in the same folder. D3 v7 is loaded from `https://d3js.org/d3.v7.min.js`.

## Direct `file://` Launch (No Server Required)

Because `synthetic-data` generates all series in memory and loads local scripts via `<script src="...">`, you can open `index.html` directly from disk:

### Linux

```bash
xdg-open tools/synthetic-data/index.html
```

### macOS

```bash
open tools/synthetic-data/index.html
```

### Windows (Command Prompt)

```cmd
start "" tools\synthetic-data\index.html
```

## Optional Local HTTP Server

If you prefer serving over `http://localhost` (for example to pass URL query parameters easily):

```bash
python3 -m http.server 8080 --directory tools/synthetic-data
```

Then open `http://localhost:8080/?generator=chirp&entity=bar&samples=256`.
