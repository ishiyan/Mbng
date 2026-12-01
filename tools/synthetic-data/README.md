# Synthetic Data Generator (`synthetic-data`)

A standalone, zero-dependency browser utility for interactively generating synthetic temporal market data, inspecting it in a single-pane D3 chart with navigation zoom, and exporting `istudy`-compatible CSV files (`bar`, `quote`, `trade`, or `scalar`).

Inspired by `projects/mb/src/lib/data/generators/` and modeled on `tools/indicator-study/` — single HTML page plus local JS modules (`d3-primitives.js` and `generators.js`), loading D3 v7 from CDN with no build step.

## Quick Start

1. Open `index.html` directly in any modern browser (works over `file://` or HTTP).
2. Select an **Entity** (`Bar`, `Quote`, `Trade`, or `Scalar`) and **Generator** in the top toolbar.
3. Adjust waveform, noise, time-schedule, and entity parameters — the chart and CSV preview update live.
4. Brush the bottom navigation pane to zoom into any sub-range (`Reset Zoom` or click outside the brush to reset).
5. Click **Save CSV** (or **Copy CSV**) to export.

### Optional URL Parameters

```text
?generator=chirp&entity=bar&samples=256&theme=dark
```

- `generator`: `chirp` | `fbm` | `gbm` | `step` | `square` | `sawtooth` | `sinusoid` | `multiSinusoid`
- `entity`: `bar` | `quote` | `trade` | `scalar`
- `samples`: integer `>= 4`
- `theme`: `light` | `dark`

## Synthetic Data Generators

All generators support waveform framing (`sampleCount`, `waveformSamples`, `offsetSamples`, `repetitionsCount`) and optional multiplicative uniform noise $\text{sample}_t = \text{mid}_t \cdot (1 + \rho_n \cdot U(-1, 1))$ with deterministic integer seeds:

| Generator | Key | Formula / Behavior |
|-----------|-----|--------------------|
| **Chirp** | `chirp` | $\beta + \alpha + \alpha \cos(\theta_t)$ sweeping period $\lambda_1 \to \lambda_L$ over $L$ samples (`linear`/`quadratic`/`logarithmic` period or frequency, uni- or bi-directional, optional warm-up periods). |
| **Fractional Brownian Motion** | `fbm` | Exact fGn via **Hosking** (Durbin-Levinson) or **Circulant** (Davies-Harte radix-2 FFT) integrated to $B_H(t)$ for $H \in (0.01, 0.99)$, normalized to $[\beta, \beta + \alpha]$ by default. |
| **Geometric Brownian Motion** | `gbm` | $S_t = S_{t-1}\exp((\mu - \tfrac{1}{2}\sigma^2)dt + \sigma\sqrt{dt}Z_t)$ with $dt = 1/(L - 1)$, normalized to $[\beta, \beta + \alpha]$ by default. |
| **Step Up** | `step` | Level $v_1$ for $L_1$ samples followed by $v_2$ for $L_2$ samples (supports step-down when $v_1 > v_2$ via one-click swap). |
| **Square** | `square` | Alternates between $\beta + \alpha$ and $\beta$ with configurable period $\lambda$ and duty cycle. |
| **Sawtooth** | `sawtooth` | $\beta + \alpha \cdot s(u)$ over $L$ samples with `linear` ($u$), `quadratic` ($u^2$), or `logarithmic` ($\ln(1 + (L-1)u)/\ln L$) shape and optional bi-directional triangle reflection. |
| **Single Sinusoid** | `sinusoid` | $\beta + \alpha + \alpha \cos(2\pi t / \lambda + \varphi\pi)$. |
| **Multiple Sinusoids** | `multiSinusoid` | $\beta + \sum_k \alpha_k (1 + \cos(2\pi t / \lambda_k + \varphi_k\pi))$ with an interactive list of components. |

## Entity Types & `istudy` CSV Compatibility

Exported CSV files default to `;` delimiter, plain dot-decimal numbers, `#`-prefixed metadata/column comments, and no uncommented header row (`hasHeader: false`), matching `istudy` out of the box:

| Entity | `istudy` `data.type` | CSV Column Order |
|--------|----------------------|------------------|
| **Bar (OHLCV)** | `"ohlcv"` (or `"bar"`) | `time;open;high;low;close[;volume]` |
| **Quote** | `"quote"` | `time;askPrice;bidPrice[;askSize;bidSize]` |
| **Trade** | `"trade"` | `time;price[;volume]` |
| **Scalar** | `"scalar"` | `time;value` |

> Note: Quote CSVs emit `askPrice` before `bidPrice` (`time;askPrice;bidPrice;askSize;bidSize`) as required by `istudy`.

### Workflow with `istudy` and `tools/indicator-study/`

1. Export a CSV from `tools/synthetic-data/index.html` (for example `chirp-bar-256.csv`).
2. Copy the generated `settings.json` snippet from the **CSV Export** panel, add desired indicators under `"indicators": [...]`, and run `istudy settings.json`.
3. Open the resulting `study-data.json` and `study-layout.json` in `tools/indicator-study/index.html`.

## Files

```text
index.html          — Standalone UI, single-pane + nav D3 chart, live CSV preview, theme editor
generators.js       — Pure-JS seeded PRNGs, 8 waveform generators, calendars, entities, CSV formatter
d3-primitives.js    — Financial chart primitives (scales, plots, crosshair annotations)
README.md           — Feature, formula, and CSV schema overview
RUNNING.md          — Launch instructions (direct file:// or local HTTP server)
```
