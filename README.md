# Interface experiments

Single-file interface experiments. Each piece is one self-contained HTML file with no build
step, no bundler, no framework and no `npm install`. Shaders are hand-written GLSL, layout is
hand-written CSS, and libraries load from a CDN at runtime.

**Live:** https://sam1983aing.github.io/

| Piece | Live | Source | Stack |
|---|---|---|---|
| Aura Break | [sam1983aing.github.io/aura-break/](https://sam1983aing.github.io/aura-break/) | [`aura-break/index.html`](aura-break/index.html) | OGL, GLSL, GSAP |

---

## New here? Start with the option that matches what you want

### 1. I just want to see it

Click the live link. Nothing to install.

https://sam1983aing.github.io/aura-break/

You need a browser with WebGL, which means any Chrome, Edge, Safari or Firefox from the last
several years. That's it.

### 2. I want to read the code

Click the source link in the table. Everything is in that one file: HTML at the top, CSS in a
single `<style>` block, the GLSL shader as a template string, and the JavaScript in one
`<script type="module">` at the bottom. There is nothing hidden in another folder.

### 3. I want to run it on my own machine

**Step 1. Get the files.** Either way works, pick one.

Without git, click the green **Code** button at the top of this page, then **Download ZIP**, and
unzip it.

With git:

```bash
git clone https://github.com/Sam1983Aing/Sam1983Aing.github.io.git
```

**Step 2. Start a local server from inside the folder.** Pick whichever you already have.

Python, which is preinstalled on macOS and most Linux systems:

```bash
python3 -m http.server 8000
```

Node, which downloads a tiny server on first run:

```bash
npx serve
```

VS Code, if you use it: install the **Live Server** extension, right-click `index.html` in the
file list, then choose **Open with Live Server**.

**Step 3. Open the address the server prints.** For `python3 -m http.server` that is
http://localhost:8000/ and the gallery appears. Individual pieces sit at paths like
http://localhost:8000/aura-break/

Press `Ctrl+C` in the terminal to stop the server when you're done.

### Why not just double-click the HTML file?

Because a double-click opens it as `file:///...` rather than `http://...`, and browsers apply
much stricter rules to that. These files use ES modules, which are one of the things those rules
restrict, and the exact behaviour differs between Chrome, Safari and Firefox. It may work for
you, it may render a black page with a CORS error in the console, and it will definitely break
the moment a piece references any local file of its own.

A local server sidesteps all of it and takes one command. Use step 3 above.

### 4. I want to reuse a piece in my own project

Copy the single HTML file into your project and open it. There are no dependencies to install
and no config to copy. Everything it needs is either inside the file or fetched from a CDN at
runtime.

If you want it to keep working without an internet connection, or years from now regardless of
what happens to those CDNs, download the libraries it imports and change the import URLs at the
bottom of the file to local paths.

---

## Troubleshooting

**The page is black and nothing happens.** Open the browser console with F12 and look at the
Console tab. If you see a CORS or module error, you opened the file directly instead of through
a local server. Go back to step 2.

**The ring never appears but the HUD does.** Your browser or machine may have WebGL disabled.
Visit https://get.webgl.org/ to check.

**`python3: command not found`.** Try `python -m http.server 8000`, or use the `npx serve`
option instead.

**`git: command not found`.** Use the Download ZIP route instead, you don't need git.

---

## The pieces

### Aura Break

A broadcast fight HUD built around a burning circular charge meter. The ring is a single
full-screen fragment shader rather than drawn geometry. It treats `r - meterR` as a signed
distance field and glows it three times at different falloffs, which fakes bloom with no
post-processing pass, then feeds polar fBm noise back into that distance so the circle itself
deforms as it burns. The meter charges over 8 seconds, detonates a white shockwave, holds for
1.4 seconds, then loops.

The giant fighter names behind the ring are not masked. The canvas sits above them with
`mix-blend-mode: screen`, so bright parts of the aura push the result toward white and optically
erase the type. That is real occlusion by light rather than a cutout.

---

## Adding a piece

Drop a folder containing an `index.html` at the repo root, add a card to the root `index.html`,
add a row to the table above, then push. It goes live a minute or so later. No Pages setup is
needed again.

## License

MIT. See [LICENSE](LICENSE).
