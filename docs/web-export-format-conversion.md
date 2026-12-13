---
title: "Export for Web & Format Conversion (WebP, AVIF, JPEG, PNG)"
description: "Batch convert photos to WebP, AVIF, JPEG, or PNG in ArtushVision AI with web resizing, sRGB conversion, SEO filenames, metadata profiles, and presets."
---

# Export for Web & Format Conversion (WebP, AVIF, JPEG, PNG)

[← Back to ArtushVision AI Home](https://vision.artushfoto.eu)

**Prepare fast-loading, SEO-ready images for websites, blogs, online portfolios, and social media directly inside ArtushVision AI. Batch convert photos—including RAW and 16-bit TIFF files—into WebP, AVIF, JPEG, or PNG without touching your original masters.**

Modern websites and search engines reward fast, properly sized images with clean filenames and accurate metadata. Instead of jumping between multiple editors and online converters, ArtushVision AI lets you export web-optimized copies straight from your tagged library in a single non-destructive step.

---

## 1. How to Open Export for Web

You can launch the **Export for Web / Convert Format** dialog from three places depending on your workflow:

* **Main Menu:** Select one or more images in the grid and go to **`File` → `Export for Web (WebP / JPEG / AVIF / PNG)...`**
* **Right-Click Context Menu:** Right-click selected photo(s) in the main grid and choose **`Export for Web (WebP / JPEG / AVIF / PNG)...`**
* **Detail Window:** Click the **`Web Export`** button directly inside the [Detailed Photo View](/docs/detail-window-interface-overview.html) toolbar to export the currently open image.

<a href="images/web-export-dialog1.webp" target="_blank" class="screenshot-link" title="Open Export for Web from the ArtushVision AI File Menu">
  <img src="images/web-export-dialog1.webp" alt="ArtushVision AI - Opening Export for Web (WebP / JPEG / AVIF / PNG) from the File menu" width="100%" class="screenshot-img" loading="lazy">
</a>

---

## 2. Built-in & Custom Export Presets

Save time on recurring publishing tasks by choosing one of the ready-to-use presets or creating your own:

| Preset | Format & Quality | Max Long Edge | Metadata Profile | Naming |
| :--- | :--- | :--- | :--- | :--- |
| **Blog WebP (1600px SEO)** | WebP (82%) | 1600 px | Web & SEO Safe (no GPS) | SEO Title |
| **Portfolio Fine Art (2048px WebP)** | WebP (88%) | 2048 px | Web & SEO Safe (no GPS) | SEO Title |
| **Social / Fast JPEG (1920px)** | JPEG (88%) | 1920 px | Web & SEO Safe (no GPS) | SEO Title |
| **Full-Res WebP Archive** | WebP (90%) | Original size | All Metadata (incl. GPS) | Original Filename |

* **Custom Presets:** Configure your preferred format, dimensions, metadata rules, and target folder, then click **Save** to store a reusable preset (or **Delete** to remove old ones).

<a href="images/web-export-dialog2.webp" target="_blank" class="screenshot-link" style="max-width: 650px;" title="Enlarge Export for Web / Convert Format Dialog">
  <img src="images/web-export-dialog2.webp" alt="ArtushVision AI - Export for Web / Convert Format dialog showing WebP preset, resizing, metadata profile, and SEO filename preview" style="width: 100%; max-width: 650px; margin: 0 auto;" class="screenshot-img" loading="lazy">
</a>

---

## 3. Format & Image Optimization

* **Supported Output Formats:**
  * **WebP (`.webp`):** Ideal balance of visual quality and small file size for websites and blogs.
  * **JPEG (`.jpg`):** Universal compatibility for social media, email, and legacy platforms.
  * **AVIF (`.avif`):** Ultra-compact next-generation web format for maximum page speed.
  * **PNG (`.png`):** Lossless output for crisp graphics and archival web assets.
* **Quality & Lossless Control:** Fine-tune compression quality from `1%` to `100%`, or enable **Lossless** mode when zero compression artifacts are required.
* **Flexible Resizing (Long Edge, Max Width, Max Height, or Max Width × Height):** Keep the original resolution or resize smoothly to standard long-edge web sizes (`2560 px`, `2048 px`, `1920 px Full HD`, `1600 px Blog`, `1200 px Web`, `800 px`, **Custom long edge**), or choose **Max width**, **Max height**, or **Max width × height** (default `1600 × 1200 px`) to fit images cleanly within a bounding box while preserving aspect ratio and never upscaling smaller photos.
* **Automatic sRGB Conversion:** Automatically converts wide-gamut images to the standard **sRGB** color profile so your photos look consistent across all web browsers.
* **RAW & 16-bit TIFF Support:** Export web-ready copies directly from RAW camera files and high-bit-depth TIFFs without intermediate manual conversion.

---

## 4. Embedded Metadata Profiles (Privacy & SEO)

Control exactly what information stays embedded inside your exported web files:

* **Web & SEO Safe (Recommended):** Keeps **Title, Description, Keywords, and Copyright** for search engines and copyright protection, while automatically stripping sensitive **GPS coordinates**.
* **All Metadata:** Preserves full **XMP, EXIF, and GPS** data—ideal for personal archives or geo-tagged galleries.
* **No Metadata:** Strips metadata for the smallest possible file size (keeps only the sRGB color profile).

---

## 5. SEO File Naming & Destination

Turn generic camera filenames like `DSC_4821.NEF` into search-friendly web URLs automatically during export:

* **Smart SEO Filename (compact, no filler + location):** Locally strips stop-words and stock filler phrases from your Title/Description and automatically enriches missing city, landmark, or country context from Description or GEO metadata (e.g., `iguazu-falls-powerful-waterfall-turbulent-water-argentina.webp`)—instant, offline, and free.
* **AI SEO Filename (from Description):** Click **`AI SEO (Description)`** inside the export dialog to generate punchy 4–6 word SEO filenames from Description + Title using your currently configured AI engine (**Cloud OpenRouter**, **Hybrid**, or **Local / Enhanced Local Ollama**). Generated slugs are cached in memory for the session and shared with Batch Rename.
* **SEO Web Filename from Title:** Converts your photo title into clean lowercase, hyphen-separated ASCII filenames (e.g., `sunset-over-alpine-lake.webp`) with an optional **Max length** limit (default `70` characters).
* **Keep Original Filename:** Preserves the original base name with the new format extension.
* **Custom Pattern:** Build your own naming structure using dynamic variables from the `{ } ▾` menu (such as `{SMART_SEO}`, `{AI_SLUG}`, `{TITLE}`, `{SEO_TITLE}`, `{DESC}`, `{SEO_DESC}`, `{ORIG}`, `{C}`, `{YYYY}-{MM}-{DD}`) with an optional **SEO format** toggle.
* **Flexible Destination:** Export into a **Subfolder inside the original folder** (default `Web_Export`), a **Custom folder**, or the **Same folder as original**.
* **Live Preview & Duplicate Protection:** Review the exact output path, filename, and character count before starting the export. Duplicate filenames are numbered automatically so existing files are never accidentally overwritten.

---

## 6. Recommended Web & Blog Workflow

Tag & Optimize Metadata ➔ Select Images ➔ Open **Export for Web** ➔ Pick a Preset (e.g., *Blog WebP 1600px SEO*) ➔ Verify Live Preview ➔ Export.

---

### [Get Started Now]
* [Download Free Lite Version](/docs/download-purchase.html)
* [Purchase Lifetime License - $39.99](/docs/download-purchase.html#buy-lifetime-license)

---

## Need Help?

Search the documentation pages directly or jump back to the main [Complete Documentation Index](/index.html#complete-documentation-index).

---

[← Back to ArtushVision AI Home](https://vision.artushfoto.eu)

[⭐ User Reviews & Testimonials](/docs/artushvision-reviews.html)

[❓ Frequently Asked Questions (FAQ)](/docs/faq.html)

[💬 Support, Bugs & Community Forum](https://github.com/Artushfoto/ArtushVision-AI/discussions)

---

*ArtushVision AI - Stability and precision for professional photography workflows.*
