# Photobook Editor Starter Kit for iOS

Turn a selection of photos into a printable photo book in your iOS app — pick a size, a style and your photos, edit the pages, preview the book as spreads and export a print PDF. Built with [CE.SDK](https://img.ly/creative-sdk) by [IMG.LY](https://img.ly).

<p>
  <a href="https://img.ly/docs/cesdk/ios/quickstart/">Documentation</a> |
  <a href="https://img.ly/showcases/cesdk">Live Demo</a>
</p>

## Getting Started

### Prerequisites

- [Xcode](https://developer.apple.com/xcode/)
- Swift 6+
- iOS 16+ deployment target

### Clone the Repository

```bash
git clone https://github.com/imgly/starterkit-photobook-editor-ios.git
cd starterkit-photobook-editor-ios
```

### Open in Xcode

```bash
open StarterKit-PhotobookEditor.xcodeproj
```

Xcode will resolve the Swift Package dependencies automatically. Select an iOS Simulator or device and press **Run** (Cmd+R).

## Configuration

### License Key

Add your CE.SDK license key in `StarterKit-PhotobookEditor/Secrets.swift`:

```swift
let secrets = Secrets(
  // ...
  licenseKey: "your-license-key"
)
```

Without a license key, the editor runs in evaluation mode with a watermark.

### Content

The designs come from the IMG.LY CDN, as in the web photobook starter kit, so the kit needs network access:

- a style scene (`.imgly`) for each size and style, with the cover, the inside pages, the spine and the back,
- about 360 page layouts for each size, grouped by their number of photos,
- the 50 example photos behind "Use examples".

They are demo content. `Content/PhotobookContent.swift` is the one protocol for all of them: pass your own
implementation to `PhotobookEditorStarterKit(content:)` to serve them from your server or the app bundle.

### Where to change things

- **Book sizes and styles** — `Model/PhotobookModel.swift`. Each size and style needs a style scene, and each size
  needs layouts of its `id`. The size and style images are in `StarterKit/Resources/`.
- **How auto-fill matches photos to slots** — `Scene/AutoFill.swift`
- **What happens when a layout is applied** — `Scene/Layouts.swift`
- **The design checks and the low resolution thresholds** — `Validation/BookValidation.swift`

## How the editor is customized

- "Create new Book" picks the size, the style and the photo placement. "Upload Photos" opens the system photo picker,
  which needs no photo library permission.
- The pages overview is the editor's own pages view mode. The cover stays first, and the spine and the back stay
  last: a page that "Move Up", "Move Down" or "Add Page" puts past them moves back. "Add Page" opens "Select
  Layout" for the new page.
- The page editor has a dock with "Pages", "Layout" and "Photos". Tapping a photo in "Photos" fills the first empty
  slot of the page. Tapping an empty slot opens the photo library with the book's photos first.
- "Select Layout" applies a layout and keeps the page's photos, with their filters and adjustments, and the text the
  user typed. Each photo is fitted to its new slot, so its crop resets. Photos that no longer fit wait for that page
  and come back without their edits when a larger layout is applied.
- The check button in the navigation bar shows the number of issues: elements outside or across the page edge, low
  resolution photos, duplicate photos, empty pages, empty slots and placeholder captions. "Select" opens the issue in
  the page editor. The check does not block the export.
- "Export" makes a PDF with one page for each book page, with crop and registration marks, and opens "Preview Book"
  with its pages: the back, the spine and the cover together, then the inside pages as facing pairs. A pinch or a
  double tap zooms in place: the whole list, or the double page on screen. "Share" shares the same PDF. Empty slots are left out. The web kit also converts the PDF to PDF/X-4; that needs a
  converter such as Ghostscript, which this kit does not add.
- "Close" in the pages overview asks before it discards the book. Books are not saved: the PDF is the result.

## Architecture

```
starterkit-photobook-editor-ios/
├── StarterKit-PhotobookEditor.xcodeproj/
├── StarterKit-PhotobookEditor/
│   ├── StarterKit_PhotobookEditorApp.swift  # @main entry point
│   ├── ContentView.swift                   # Root view launching the starter kit
│   └── Secrets.swift                       # License key configuration
└── StarterKit/
    ├── PhotobookEditorStarterKit.swift     # The flow: create, editor, preview and export
    ├── Content/                            # Where the scenes, layouts and example photos load from
    ├── Editor/                             # Editor configuration, callbacks and components
    ├── Model/                              # Sizes, styles and the book session
    ├── Photo/                              # Photo picker import
    ├── Render/                             # The PDF export and the preview of its pages
    ├── Scene/                              # Placeholders, auto-fill, pages and layouts
    ├── Screens/                            # The kit's own screens and sheets
    └── Validation/                         # The design checks
```

## Documentation

For complete integration guides and API reference, visit the [CE.SDK iOS Documentation](https://img.ly/docs/cesdk/ios/quickstart/).

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<p align="center">Built with <a href="https://img.ly/creative-sdk?utm_source=github&utm_medium=project&utm_campaign=starterkit-photobook-editor">CE.SDK</a> by <a href="https://img.ly?utm_source=github&utm_medium=project&utm_campaign=starterkit-photobook-editor">IMG.LY</a></p>
