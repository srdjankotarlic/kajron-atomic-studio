# Kyron Studio

**Create scrolling video tickers and transparent lower thirds on Windows and Mac.**

**[Buy Kyron Studio](https://srdjankotarlic.github.io/protimer/kyron-studio/)** · [Srpski](https://srdjankotarlic.github.io/protimer/kyron-studio/sr/) · [Serbian documentation](docs/README.sr.md)

Type your text, add a logo or client artwork, and export a looping video for a live show, venue screen or edit. Choose WebM or MOV for transparency and MP4 for an opaque overlay. Rendering runs offline after installation.

## Purchase and install

1. Open the [Kyron Studio purchase page](https://srdjankotarlic.github.io/protimer/kyron-studio/) for current pricing and checkout.
2. Accept the installation invitation using the same personal GitHub account used to buy.
3. Open the download page from the purchase page and select your installer.

| System | Installer |
| --- | --- |
| Windows 10/11 x64 | Run `Kyron-Studio-Windows-Setup.exe`, or extract the portable ZIP and run `Kyron Studio.exe`. |
| macOS 13+ on Apple Silicon | Extract `Kyron-Studio-macOS.zip` and move the app to Applications. |

The app starts in English. Choose **Srpski** from the language menu to switch. Your preference is saved and your ticker text stays as entered.

The video engine is included. Check the downloads against `SHA256SUMS.txt`. The Windows installer is unsigned and the Mac app is ad-hoc signed and not notarized.

## Features

- Scrolling left/right or a static ticker, with a live preview and complete text cycles.
- Font size, bold and uppercase, text/bar/accent colors, opacity and corner radius.
- **15 editable designs**, from LIVE and breaking news to sports, glass, gradients and text only.
- Import client **PNG, JPG, WebP and self-contained SVG** artwork, logos and images.
- Up to 12 image layers: drag, resize, position, change opacity, fit/crop and stacking order.
- Save up to 12 personal designs; projects embed their images for use on another computer.
- Optional fixed label with editable wording, letter case, color and shape. Ticker height, frame position and margins.
- **Text only** mode: letters over a fully transparent background, without the bar or label.
- Import **TTF, OTF, WOFF and WOFF2** fonts into the app's private font library.
- WebM VP9, MOV PNG or ProRes 4444, and MP4 H.264 output.
- Smaller file, balanced and highest quality settings; strip-only or full-frame export.
- 720p, 1080p, 1440p, 4K or custom dimensions; 25/30/50/60 FPS.
- Save/open JSON projects on either platform. Imported fonts persist after restart.
- Offline operation, native save dialogs, progress and export cancellation.

## Make your first ticker

1. Enter your text in **Text**. Line breaks become bullet separators.
2. Adjust **Style** and **Motion**, or choose a preset.
3. For transparent letters only, enable **Text only — fully transparent background**.
4. Choose **Smaller file** and **Ticker strip only** to reduce file size.
5. Click **Save WebM**, **Save MOV** or **Save MP4** and choose a folder. The save dialog starts at your Desktop. Wait for the export to finish.

| Format | Transparency | Best use |
| --- | --- | --- |
| WebM / VP9 | Yes | Small transparent overlays for OBS; encoding can take longer. |
| MOV / PNG | Yes | Lossless graphics with alpha, smaller than ProRes for typical tickers. |
| MOV / ProRes 4444 | Yes | Editing workflows; available under Highest quality and produces large files. |
| MP4 / H.264 | No | Small video with an opaque background. Disabled in Text only mode. |

File size depends on text length, duration, dimensions, frame rate and content.
Compression keeps the whole text cycle. A very long line at a large font size may
exceed the 32760-pixel text texture limit; reduce the font size or shorten the text
if prompted.

## Client artwork and your own designs

Under **Your graphics and images**, choose **Import ticker artwork** for a client’s
background or **Add logo or image** for a separate element. A wide background
adjusts the strip height; a taller image starts in full-frame mode. Imported SVGs
are rasterized once into local PNG images, including their transparency.

Select a layer, then drag it in the preview or edit its X/Y, width/height and
opacity. Choose coordinates relative to the **ticker strip** or the **full frame**,
place the image behind/above the text, and choose fit, crop or stretch. For images
outside the strip, export **Full frame**. **Text position on artwork** sets the
text area independently of the images.

The 15 designs include text only, Studio, Live, News, Breaking, Sports, Business,
Rounded, Glass, Outline, Gradient, Diagonal, Double stripe, Neon and Minimal.
Edit colors and shapes under **Style**, and edit the leading label in **Text**.
Use **Save my design** to reuse your layout and chosen font without replacing the
ticker text. Designs saved before 2.0.1 remain usable; save them again once to
record their font.
The prominent **Text only · no graphics** switch hides every artwork layer while
keeping its settings, and exports only letters over transparent pixels.

Image inputs: static PNG, JPG/JPEG, WebP and self-contained SVG, up to 20 MB per
source. SVG cannot load external files or run scripts. Images are normalized to
PNG, up to 4096 px per side and 8 MB each. The local library holds 64 images / 64 MB.
A project has up to 12 layers and embeds the referenced images (up to 64 MB per
JSON project). Original client files are never modified. Older app versions can
read legacy projects but cannot reproduce these new image/design features.

## Use it in OBS Studio

1. Open **Sources → + → Media Source**.
2. Enable **Local File** and select your exported video.
3. Enable **Loop**. Optionally enable **Restart playback when source becomes active**.
4. Place the source above cameras and other content, and position it at the bottom.
5. Use **Add Existing** to reuse the same Media Source in another scene.

This app produces media files. You do not need a Browser Source or a hosted web page.

## Fonts and portable projects

In **Text**, click **Add fonts…** and choose one or more font files. They appear
with the **Your font** label and remain available after restart. Limits: 32 fonts,
10 MB per font and 40 MB in total. Importing a font does not install it system-wide.

On another computer, import the same original font before opening its project.
A missing font falls back to Arial with a notice. Exported videos already contain
the rendered letters and do not require the font on the OBS playback computer.

Save/open projects with **Ctrl+S / Ctrl+O** on Windows or **⌘S / ⌘O** on macOS.
Projects are compatible across platforms, including older Kajron Studio projects.
Projects embed their used graphics, but do not embed font files. No user graphics,
fonts or projects are shipped in releases.

## Source, build and verification

Application code: **MIT**. The separate encoder and bundled runtime retain their
own licenses. See [third party notices](THIRD_PARTY_NOTICES.md),
[build instructions](docs/BUILD.md) and [validation notes](docs/VALIDATION.md).
Exact encoder source archives and build recipes accompany the binary downloads.

Found a problem? [Open an issue](https://github.com/srdjankotarlic/kajron-atomic-studio/issues)
with your OS, app version, export format and steps to reproduce it. Please use
sample text rather than private projects.

Search terms: OBS Studio ticker generator, news ticker, chyron, lower thirds,
transparent video overlay, scrolling text, livestream graphics, kajron generator,
generator kajrona, srpski, English, Windows, macOS, offline.
