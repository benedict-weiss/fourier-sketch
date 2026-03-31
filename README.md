# Fourier Sketch

**Live demo:** https://benedict-weiss.github.io/fourier-sketch/

Draw a shape, watch it get reconstructed by spinning circles.

## What it does

You draw a freehand closed shape on the canvas. The app computes a Discrete Fourier Transform of the path (treated as a complex signal x(t) + i·y(t)), then animates a chain of rotating circles — **epicycles** — whose tip traces the Fourier approximation of your shape.

A slider lets you control how many harmonic components are included. Fewer harmonics = blocky approximation; all of them = near-perfect reconstruction.

## How to use

1. Open `index.html` in any modern browser — no build step, no server needed
2. Click and drag to draw a shape
3. Release the mouse — the DFT runs and the animation starts
4. Drag the **Harmonics** slider to add or remove frequency components
5. Draw again at any time (no need to hit Clear first)

## How it works

- The drawn path is resampled to 512 evenly-spaced points using arc-length parameterization
- A DFT is computed: for each frequency k, `X[k] = Σ x[n]·e^(−2πi·k·n/N)`
- Frequency components above N/2 are mapped to negative frequencies (standard DFT convention)
- Components are sorted by amplitude descending; the slider selects the top N
- Each frame, epicycles are drawn as a chain: each circle rotates at its DFT frequency, radius = amplitude
- The tip traces an amber glowing path with a fading tail

## Implementation notes

- Pure vanilla HTML/CSS/JS — no frameworks, no libraries, no build tools
- DFT uses incremental twiddle-factor rotation (O(N²) but avoids N² trig calls)
- Everything in one `index.html` file
