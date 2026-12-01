# David H. Collier

One-page portfolio and experience site, live at https://dcollierphoto.github.io/

- `index.html` the whole page (styles and script inline)
- `img/` its photos, copied from the Moment Frame site repo (dcollierphoto/clients)
- The 3D bottle and gift box are iframes from https://dcollierphoto.github.io/wild-groves-box/ (`?embed` hides their controls)
- Napa cover section: replace the `.ph` placeholders with images when the files arrive
- `napa.enc.json`: the Napa cover section (mockup, final, scout, on-set photos), encrypted with a password (AES-GCM, PBKDF2-SHA256, 600k rounds). The page decrypts it in the browser. The raw images are deliberately NOT in this public repo until the cover is released (Dec 14, 2026). A link ending `#pw=<password>` opens it directly.
- `David-H-Collier-Resume.pdf`: the designed one-page resume. Its source is `_resume/resume.html` (fonts from @fontsource Jost/Newsreader/Inter, images from `img/`), printed to PDF with Chromium.
