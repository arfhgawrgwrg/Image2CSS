# Image2CSS

<p align="center">
  <img src="assets/logo.png" alt="Image2CSS" width="640">
</p>

<p align="center">
  <b>Turn any picture into a theme for mr man's downloader.</b><br>
  Pick a picture, tweak the look, save one <code>.css</code> file, import it. No install, no building, no code.
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#how-to-use-it">How to use it</a> ·
  <a href="#tips">Tips</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#what-is-inside-the-css-file">CSS structure</a> ·
  <a href="#disclaimer">Disclaimer</a>
</p>

---

## What it does

Image2CSS looks at a picture, picks a color palette from it (window, cards, text, buttons, highlights), and saves everything as a single `.css` file. The picture is stored inside that file as the window background, so the `.css` is all you need to share or keep.

You then import that file into mr man's downloader and it becomes a custom theme.

<p align="center">
  <img src="assets/workflow.png" alt="Drop a picture, tweak the look, save CSS, import in the downloader" width="900">
</p>

## Getting started

1. Download **Image2CSS.exe**.
2. Double-click it. There is nothing to install and nothing else to download.

> **Windows may warn you the first time.** If you see a blue "Windows protected your PC" screen, click **More info**, then **Run anyway**. This is normal for small programs that are not code-signed.

## How to use it

### 1. Open a picture

Drag a picture onto the window, click the big preview area, or press **Open picture...**. These formats work: PNG, JPG, WebP, BMP and GIF. A picture with transparent parts is placed on a white background.

The moment it loads, Image2CSS picks a palette and shows a live preview of what the downloader will look like.

### 2. Tweak it

The window is split into the preview, the palette, and the controls on the right.

<p align="center">
  <img src="assets/window.png" alt="The Image2CSS window with numbered areas (illustration)" width="900">
  <br><sub>The Image2CSS window (illustration). The numbers match the list below.</sub>
</p>

| # | Area | What it does |
|---|------|--------------|
| 1 | **Open picture...** | Choose a picture. The file name and size show underneath. |
| 2 | **Live preview** | A mock of the downloader drawn with your current colors, fade and card transparency. It updates as you change anything. |
| 3 | **Palette** | 12 color swatches. Click one to open a color picker and change that color. |
| 4 | **Theme name / Window style** | The name the theme will have in the downloader (it starts as the picture's file name). Window style is **Auto**, **Dark** or **Light**. Auto decides from the picture. |
| 5 | **Fade, Card transparency, Keep in view** | See the next section. |
| 6 | **Embed the picture / Shrink picture to** | Controls whether the picture goes inside the CSS, and how big it is. |
| 7 | **Save CSS...** | Writes the theme file. |

**The palette swatches**

| Swatch | Used for |
|--------|----------|
| Window / Alt | Window background and the alternate background |
| Card / Input | Card backgrounds and text boxes |
| Border / Accent | Outlines, hover and tab surfaces |
| Text / Muted | Normal text and quieter text |
| Highlight / Highlight 2 | Buttons and dots, and titles and links |
| Success / Danger | Finished items and errors |

Hover a swatch to see its internal name.

### 3. The sliders

- **Fade over picture** (0 to 95%): how much the window color is laid over the picture. Low shows the picture at full strength, high hides it so text is easier to read.
- **Card transparency** (0 to 95%): how see-through the cards are. At 0% the cards are solid. Raise it and the picture shows through them.
- **Keep in view**: when the downloader window is narrower than your picture, which side of the picture stays visible: **Left side**, **Center** or **Right side**.

<p align="center">
  <img src="assets/card-transparency.png" alt="The same theme at 0, 50 and 85 percent card transparency (illustration)" width="900">
  <br><sub>The same theme at three card transparency settings (illustration).</sub>
</p>

### 4. Picture settings

- **Embed the picture in the CSS**: leave this ticked if you want the picture as the background. Untick it for a colors-only theme, which makes a tiny file.
- **Shrink picture to** (400 to 4000 px, default 1600): big pictures are scaled down to this size before they are stored. Lower numbers make a smaller `.css` file.

### 5. Save it

Press **Save CSS...** and choose where to put the file. The name box suggests the picture's name, in the picture's folder. The bar at the bottom of the window confirms when it is saved.

### 6. Import it into the downloader

1. Open mr man's downloader.
2. Go to **Settings > General > Custom theme editor**.
3. Press **Import CSS...** and pick your `.css` file.
4. Adjust anything you like, then press **Save theme**.

Your theme now appears in the downloader's Theme list.

> Card transparency can also be changed in the downloader itself, on any theme, under **Settings > Look & performance > Card transparency**. You do not need a custom theme for that.

## Tips

- **The colors are not what you wanted?** Click any swatch and change it. Press **Pick colors again** to throw your edits away and let Image2CSS choose again.
- **Changing Window style picks the colors again.** Choose Dark or Light first, then fine-tune the swatches afterwards.
- **Text hard to read over a busy picture?** Raise **Fade over picture** a little.
- **Want the picture to show through the cards?** Raise **Card transparency**, and raise the fade too if text gets hard to read.
- **Sharing a theme?** Send the `.css` file. The picture is inside it.
- **Huge `.css` file?** Lower **Shrink picture to**, or untick **Embed the picture**.

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| "Could not open that file as a picture" | The file is not a picture Image2CSS can read. Try saving it as PNG or JPG first. |
| Windows blocks the exe | Click **More info**, then **Run anyway**. |
| Import CSS says no colors were found | Make sure you picked the `.css` file saved by Image2CSS, not the original picture. |
| The cards are not see-through in the downloader | Make sure your downloader is the latest version, which supports card transparency. |
| The picture does not show in the downloader | Check that **Embed the picture in the CSS** was ticked when you saved. |

## What is inside the CSS file

The `.css` file is plain text. Every color is a `--md-*` variable at the top, followed by the picture:

```css
:root {
  --md-name: "sunset";
  --md-bg: #17122b;
  --md-card-bg: #211a3d;
  --md-fg: #f1edff;
  --md-highlight: #ff7ac6;
  /* ...the rest of the palette... */
  --md-veil: 0.35;
  --md-anchor-x: 1;
  --md-card-alpha: 1;
}
body { background-image: url("data:image/jpeg;base64,..."); }
```

You can open it in any text editor and change a color by hand if you like.

---

## Disclaimer

Image2CSS is a tool for creating custom themes from user-provided images. Users are responsible for ensuring they have the necessary rights, licenses, or permissions to use any images they import, embed, or distribute through generated CSS files.

- **Copyright:** Only use images you own, have permission to use, or are otherwise legally permitted to use.
- **Generated files:** Image2CSS does not verify image ownership, copyright status, or licensing. Generated CSS files may contain embedded copies of the images provided by users.
- **Distribution:** Users are responsible for ensuring that sharing or distributing generated CSS files, including any embedded images, does not violate copyright laws or third-party rights.
- **Relationship to mr man's downloader:** Image2CSS is designed specifically to work with mr man's downloader as a companion theming tool.

Image2CSS is provided "as is", without warranties of any kind. The developer is not responsible for how users choose to use, modify, or distribute generated themes or their contents.

By using Image2CSS, you acknowledge that you are responsible for the content you import and the files you create or distribute.

---

<p align="center">
  <img src="assets/icon.png" alt="" width="64"><br>
  <sub>Image2CSS - made for mr man's downloader</sub>
</p>
