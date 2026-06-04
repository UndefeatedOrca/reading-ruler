# Reading Guide Browser Extension

A digital version of the physical translucent reading guide — a tinted overlay with a clear focus strip and underline that helps you track lines of text while reading. Navigates line-by-line through actual rendered text, including wrapped lines within paragraphs.

Vibe coded with Claude Sonnet 4.5-6
---

## Installation (Edge / Chrome / Brave)

1. Open your browser and go to `edge://extensions` (or `chrome://extensions`)
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked**
4. Select the `reading-guide-extension` folder
5. The extension icon will appear in your toolbar

---

## Usage

### Placing your reading line

- Press **Alt+R** anywhere on the page — your cursor becomes a crosshair, click to place the line
- Or click the extension icon → **"Click to place reading line"**
- Or click the extension icon → flip the toggle **ON** to activate at the current scroll position

### Moving the line

- **↓ Arrow** — move down one line
- **↑ Arrow** — move up one line

Navigation follows actual rendered lines, including wrapped text within long paragraphs. Arrow keys are ignored when focus is in a text field.

### Turning it off

- Press **Esc** on the page
- Or flip the toggle in the popup

---

## Settings

Settings are grouped into collapsible sections in the popup. All settings save automatically and persist across sessions and page loads.

### Overlay

| Setting | Description |
|---|---|
| Tint Opacity | How dark the overlay is above and below the reading strip |
| Strip Height | Height of the clear reading window. Auto-detected on activation; click ↺ to re-detect |
| Tint Color | Color of the overlay tint |
| Link Underline to Tint | Automatically derives the underline color from the tint |
| Underline Color | Color of the focus underline (unlocked when link is off) |
| Focus Strip Tint | Optional subtle tint applied to the clear reading strip itself (collapsed by default) |

### Mouse Mode

Switches the line from keyboard-controlled to cursor-following.

| Setting | Description |
|---|---|
| Mouse Follow | Line tracks your cursor position instead of snapping to DOM lines |
| Strip Height | Height of the reading strip in mouse mode |
| Nudge Step | Distance the line moves per arrow keypress when mouse follow is active |
| Scroll Sensor | Shows a thin strip on the edge of the screen; hover it to scroll the page |
| Sensor Side | Which edge the scroll sensor appears on (Left / Right) |

### Typography

Applies to the current page immediately. Useful for readability and dyslexia support.

| Setting | Description |
|---|---|
| Font Override | Replace the page font. Options: Off, Atkinson Hyperlegible, OpenDyslexic, Lexend, Comic Sans, Verdana |
| Letter Spacing | Increases spacing between characters |
| Line Height | Increases line height above the page's native value |
| Column Width | Narrows the page body to a comfortable reading width (40–80% of viewport) |

Font overrides use bundled font files and apply with high specificity. Icon fonts (Font Awesome, Material Icons, etc.) are automatically excluded.

### Scroll

| Setting | Description |
|---|---|
| Scroll Mode | **Center** — scrolls the next line to the middle of the screen. **Fixed Line** — the page scrolls under the line so the underline stays stationary |

### Paragraph Shading

| Setting | Description |
|---|---|
| Alternating Shade | Applies a subtle background tint to alternating paragraphs and list items to help distinguish lines of text |
| Shade Color | Color of the alternating shade |
| Opacity | How strong the shade is |

---

## Tips

- **Alt+R** is the fastest way to start reading — click once to place, then use arrow keys
- **Strip Height** is auto-detected when you activate; click the ↺ reset button if the strip doesn't match your font size after changing fonts or zoom level
- **Fixed Line** scroll mode feels most like a physical reading ruler — the text moves, the line stays put
- **Atkinson Hyperlegible** is a good general-purpose legibility font; **OpenDyslexic** and **Lexend** are designed specifically for readers who struggle with standard typefaces
- Increasing **Letter Spacing** and **Line Height** together often has more impact than font choice alone
- **Column Width** is useful on wide-layout sites where text stretches across the full screen
- The **Alt+R** shortcut can be reassigned at `edge://extensions/shortcuts` (or `chrome://extensions/shortcuts`)

---

## Known Limitations

- Does not work inside cross-origin iframes
- The browser's built-in PDF viewer is sandboxed — the overlay won't appear on PDF pages
- Some sites with extremely high z-index elements may appear above the overlay
- Font overrides use `!important` and high-specificity selectors; a small number of sites with inline styles may resist them
- On single-page apps (SPAs) that replace the entire document, typography settings are automatically re-injected if removed
