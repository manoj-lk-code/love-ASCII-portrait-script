# ASCII Portrait Studio ♥

Turn any photo into a glowing ASCII portrait made of letters and symbols. It appears out of the dark with a short cinematic intro. Everything runs in your browser: no install, no server, and your photo is never uploaded anywhere.

The whole app is one file: [`index.html`](index.html).

---

## What it does

1. You pick a photo.
2. The screen starts completely black.
3. A light or flash slowly appears, then the portrait builds itself out of characters like `. , : ; i 1 t f L C G 0 8 @`.
4. It ends on a still portrait in colour, which you can save as an image or download as a video.

## Quick start

### Option 1: open the file (no setup)

1. Download this repository: **Code → Download ZIP** on GitHub, then unzip it.
   Or clone it:
   ```bash
   git clone https://github.com/manoj-lk-code/love-ASCII-portrait-script.git
   ```
2. Double-click `index.html`. It opens in your browser.
3. Click **Choose a photo**, and the intro plays.

### Option 2: share it as a link (GitHub Pages)

1. On GitHub, open this repository's **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*, **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
3. After a minute, the page is live at:
   `https://manoj-lk-code.github.io/love-ASCII-portrait-script/`
4. Send that link to anyone. They open it and add their own photo.

### Option 3: run a small local server (optional)

Opening the file directly works, but some browsers handle downloads better from a local server:

```bash
cd love-ASCII-portrait-script
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

---

## How to use it

### 1. Add a photo
Click **Choose a photo**, drag and drop a photo onto the page, or paste one with `Ctrl+V` / `Cmd+V`. JPG, PNG, WebP and HEIC (in Safari) work. The page opens with a sample heart until you add a photo.

**Tips for the best result:**
- Use a photo where the face is well lit and fills most of the frame.
- A plain or darker background makes the face stand out most.
- Portrait (tall) photos are fine: the picture shrinks to fit the screen.

### 2. Pick an intro
Each intro plays once and ends on the still portrait. Click one to preview it.

| Intro | What happens |
|---|---|
| **Spark** | A small point of light flickers in the centre, flashes white, then a burning ring of light spreads outwards and leaves the portrait behind it. |
| **Darkroom** | A warm light leak sweeps across like old film, and the portrait develops the way a photo does: brightest parts first, then the shadows. |
| **Stardust** | Specks of light drift in the dark, there is a flash, then every speck flies along a curved path into its place in the face. |

Click the picture or **Play** to watch it again.

### 3. Pick a colour
- **Photo colours:** each character keeps the real colour from your photo (default).
- **Gold:** warm gold tones.
- **Moonlight:** cool silver-blue tones.

Changing the colour updates the finished portrait straight away.

### 4. Fine-tune (optional)
Open **Fine-tune the picture**:

| Setting | What it changes | Range |
|---|---|---|
| **Detail** | How many characters wide the portrait is. More means sharper, with smaller characters. | 60–240 (default 160) |
| **Contrast** | Makes darks darker and lights lighter. | 0.5–2.5 (default 1.0) |
| **Brightness** | Makes the whole portrait lighter or darker. | −100 to 100 (default 0) |

### 5. Show it off
- **Full screen** fills the screen with the portrait and plays the intro again. Press `Esc` to leave; the finished portrait stays on screen.
- **Save image** gives you a still image of the finished portrait. Right-click it (long-press on a phone) and save it.
- **Download video** records the full intro, plus 2 seconds of the finished portrait, and downloads it.
  - Chrome, Edge and Safari save an `.mp4` where the browser supports it, otherwise a `.webm`.
  - Keep the tab open and visible while it records (about 6–8 seconds). The other buttons are paused until it finishes.
  - The video also appears under the picture, so you can save it from there if the download didn't start.

---

## Privacy

The photo is read and processed only inside your browser, using the HTML canvas. Nothing is uploaded, stored or sent anywhere. Close the tab and it's gone. The only things the page loads from the internet are two fonts from Google Fonts.

## Browser support

| Browser | Portrait and intros | Video download |
|---|---|---|
| Chrome / Edge (desktop) | ✅ | ✅ MP4 (recent versions) or WebM |
| Safari (Mac / iPhone) | ✅ | ✅ MP4 |
| Firefox | ✅ | ✅ WebM |
| Phones | ✅ | Works on most recent phones; a computer is more reliable |

If someone has "reduce motion" turned on in their system settings, the portrait shows straight away without the intro (except when recording a video).

---

## How it works

1. **Shrink the photo:** the photo is scaled down in halves, for clean averaging, to a small grid: one cell per character. Each row covers twice the height of a column, because characters are about twice as tall as they are wide.
2. **Measure brightness:** each cell's brightness is worked out from its colour (`0.299·R + 0.587·G + 0.114·B`).
3. **Auto-levels:** brightness is stretched between this photo's own darkest and brightest 1%, so every photo uses the full range.
4. **Sharpen:** a light unsharp mask (each cell minus the average of its neighbours) keeps eyes, lips and outlines readable.
5. **Pick a character:** brightness picks a character from the ramp ` .,:;i1tfLCG08@`, from empty (dark) to dense (bright), because the portrait is drawn as light on a black screen.
6. **Colour:** in Photo colours, each character keeps the hue of its pixel, adjusted to the character's brightness.
7. **Animate:** each intro is a short timeline (about 4–5.5 seconds) drawn on a `<canvas>` every frame. A soft glow (bloom) is made by drawing blurred, scaled-down copies of the frame back on top.
8. **Record:** the video uses the browser's built-in `canvas.captureStream()` and `MediaRecorder`.

No libraries and no build step: plain HTML, CSS and JavaScript.

## Troubleshooting

| Problem | Fix |
|---|---|
| The portrait doesn't look like the photo | Raise **Detail**, try a better-lit photo, or adjust **Contrast** and **Brightness**. |
| The face is too dark or washed out | Move **Brightness** up or down; lower **Contrast** if it looks harsh. |
| "This browser can't record video" | Use a recent Chrome, Edge or Safari on a computer. |
| The video is choppy | Close other heavy tabs, or lower **Detail** a little before recording. |
| The video download didn't start | Use the video shown under the picture: right-click (long-press on a phone) → *Save video* |
| Full screen does nothing | Some phones and embedded views don't allow full screen; use the normal view. |

## Project structure

```
love-ASCII-portrait-script/
├── index.html   # the whole app: layout, styles and script
└── README.md    # this file
```
