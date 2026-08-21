# Sam1983Aing.github.io

Single-file interface experiments. Each piece is one self-contained HTML file with no build
step, no bundler and no framework. Shaders are hand-written GLSL, layout is hand-written CSS,
and libraries are pulled from a CDN at runtime.

**Live:** https://sam1983aing.github.io/

## Pieces

| Piece | Live | Source | Stack |
|---|---|---|---|
| Aura Break | [sam1983aing.github.io/aura-break/](https://sam1983aing.github.io/aura-break/) | [`aura-break/`](aura-break/index.html) | OGL, GLSL, GSAP |

### Aura Break

A broadcast fight HUD built around a burning circular charge meter. The ring is a single
full-screen fragment shader rather than drawn geometry. It works by treating `r - meterR` as a
signed distance field and glowing it three times at different falloffs to fake bloom with no
post-processing pass, then feeding polar fBm noise back into that distance so the circle itself
deforms as it burns. The meter charges over 8 seconds, holds a white shockwave for 1.4 seconds,
then loops.

The giant fighter names are not masked. The canvas sits above them with `mix-blend-mode: screen`,
so bright parts of the aura drive the result to white and optically erase the type. That is real
occlusion by light.

## Running locally

No build step. Serve the folder over http so the ES module imports resolve:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/

## Adding a piece

Drop a folder containing an `index.html` at the repo root, then add a card to the root
`index.html` and a row to the table above.

## License

MIT
