---
title: "Settings and Configuration Guide"
description: "Customize ArtushVision AI for your workflow. Configure workspace themes, CSV templates, category matrix mapping, geocoding, and settings backups."
---

# Settings and Configuration

[← Back to ArtushVision AI Home](https://vision.artushfoto.eu)

**ArtushVision AI is designed to be highly adaptable. The Settings panel allows you to tailor the application interface, AI behavior, and distribution logic to match your specific professional photography or videography workflow.**

The configuration suite is divided into several specialized tabs, each focusing on a different aspect of the metadata and distribution process.

Go to `Top Menu` → `File` → `Settings`

<a href="/docs/images/settings.webp" target="_blank" class="screenshot-link">
  <img src="/docs/images/settings.webp" alt="ArtushVision AI settings and configuration panel for workflow customization" width="100%" class="screenshot-img" loading="lazy">
</a>

---

## Workspace and UI Customization

A comfortable workspace is essential for long editing sessions. ArtushVision AI allows you to adjust the interface to suit your monitor size and visual preferences.

* **Thumbnail Management:** Adjust the height and quality of grid thumbnails. Smaller thumbnails allow for more assets on screen, while larger ones are better for visual verification.
* **Typography and Layout:** Customize global font sizes and the height of metadata fields. This is particularly useful for managing long descriptions or extensive keyword lists.
* **Theme and Visibility:** Toggle specific UI elements to reduce clutter and focus strictly on the metadata fields you use most frequently.
* **Persistent Window Geometry:** Every dialog and window within the application can be freely resized to fit your workspace. The software automatically saves these dimensions upon closing and restores them on the next launch, ensuring a perfectly tailored layout across different monitor resolutions.

Go to `Top Menu` → `File` → `Settings` → `Grid Appearance`

  <a href="/docs/images/grid-appearance.webp" target="_blank" class="screenshot-link" style="max-width: 300px; margin: 20px 0;">
  <img src="/docs/images/grid-appearance.webp" alt="ArtushVision AI workspace grid appearance and thumbnail layout interface" style="width: 300px;" class="screenshot-img" loading="lazy">
</a>

---

## AI and Video Tuning

Fine-tune how the AI engine interacts with your media, especially when dealing with complex video files.

* **Video Frame Logic:** Set the number of keyframes (3 to 20) the internal FFmpeg engine extracts for analysis. More frames provide more context but increase processing time.
* **Economy Mode (Collage) Configuration:** Enable or disable the automatic stitching of video frames into collages to optimize <a href="/docs/ai-metadata-generation-cloud-local-ollama.html#4-tier-ai-engine-choose-your-processing-path">Cloud AI</a> token usage and reduce costs.
* **Model Context Limits:** Define the VRAM limits for <a href="/docs/local-ai-model-manager-ollama.html">local Ollama models</a> to ensure the application remains stable based on your specific GPU hardware.
* **Automatic Metadata Backups (CSV / XMP / JPG):** Choose which backups are created automatically when saving metadata — **CSV** backup (enabled by default on first launch), **XMP** sidecar backup, and original **JPG** backup (`.original`). Your selections are remembered across restarts and remain fully backwards-compatible with existing `config.json` configuration backups.

Go to `Top Menu` → `File` → `Settings` → `Video and RAW`

  <a href="/docs/images/video-analysis-economy-mode.webp" target="_blank" class="screenshot-link" style="max-width: 400px; margin: 20px 0;">
  <img src="/docs/images/video-analysis-economy-mode.webp" alt="ArtushVision AI video analysis framework and cloud AI economy mode setup" style="width: 400px;" class="screenshot-img" loading="lazy">
</a>

---

## Language, Spell Check, and Autocomplete

Ensure your metadata is flawless and quickly entered with advanced linguistic tools. ArtushVision AI provides comprehensive text assistance tailored to your workflow.

* **Dual-Language Spell Check:** Set both a primary and a secondary language (e.g., English and Spanish) to simultaneously detect typos across bilingual metadata without switching settings.
* **Smart Autocomplete:** Speed up manual data entry with predictive text. You can also enable online suggestions (via Google/Datamuse) to pull in contextually relevant words and corrections as you type.
* **Hover Translation:** Select a target language to instantly translate AI-generated or existing keywords simply by hovering your mouse over them.
* **Diacritics Control:** Choose whether the AI should output text with or without diacritics (accents), ensuring compatibility with stock agencies that have strict character formatting rules.

Go to `Top Menu` → `File` → `Settings` → `Language and AI`

<a href="/docs/images/language-spell-synonyms.webp" target="_blank" class="screenshot-link" style="max-width: 400px; margin: 20px 0;">
  <img src="/docs/images/language-spell-synonyms.webp" alt="ArtushVision AI dual language dictionary spell check and autocomplete tools" style="width: 400px;" class="screenshot-img" loading="lazy">
</a>

---

## Advanced CSV Template Editor

The CSV Editor is a powerful tool for reverse-engineering agency requirements or creating custom export formats for internal databases.

* **Template Mapping:** Load an existing CSV file from any agency, and the application will help you map its columns to ArtushVision AI fields (Title, Keywords, Categories, etc.).
* **Custom Headers:** Define specific header names required by niche stock agencies or private archives.
* **Export Presets:** Save your mappings as presets that can be instantly assigned to different FTP servers in the <a href="/docs/global-stock-distribution-ftp.html">Distribution module</a> (including built-in presets for `Getty Photo`, `Getty Video`, `Dreamstime-Video`, `Envato stock video`, `Pond5`, `Shutterstock`, and more).
* **Configurable Per-Template Export Limits:** Set optional **Title max**, **Description max**, and **Keywords max** limits (`0 = Off`) per template (with smart agency defaults like Pond5 80 chars or Envato 100 chars). Oversized titles are cleanly shortened at sentence or clause boundaries only inside the exported CSV—your original file metadata is never altered.
* **Fill Downloaded Agency CSV (Pixta / Motion Elements):** For agencies that require you to download a pre-generated CSV with platform IDs (`file_id`, `Code`, `clipid`) and upload it back, use **File → Fill Downloaded Agency CSV** (or **Export CSV** context menu) to match rows by filename, preserve all original headers, IDs, and quoting (`QUOTE_ALL`), and automatically fill in your metadata.

Go to `Top Menu` → `File` → `Settings` → `CSV Templates`

<a href="/docs/images/csv-template-editor.webp" target="_blank" class="screenshot-link">
  <img src="/docs/images/csv-template-editor.webp" alt="ArtushVision AI custom CSV template editor and field mapping system" width="100%" class="screenshot-img" loading="lazy">
</a>

---

### Multi-Agency CSV Export

Export assets for multiple stock agencies using different CSV formatting requirements.

* Export selected assets using multiple agency templates,
* Save custom column mappings and delimiter settings for recurring workflows,
* Support agency-specific fields such as categories and editorial information where required.

---

## The Category Matrix

The Category Matrix is the translation engine of ArtushVision AI. It ensures that your internal organization is correctly interpreted by different stock agencies.

* **ID Mapping:** Enter the specific numerical or text IDs used by agencies like Adobe Stock, Shutterstock, or Dreamstime for various categories.
* **Media Type Logic:** Apply different category rules for Photo and Video assets, ensuring each media type is funneled into the correct commercial bin.
* **Master Category Definition:** Create your own set of Master Categories that serve as the source for all agency-specific translations.

Go to `Top Menu` → `File` → `Settings` → `Category Mapping Matrix`

<a href="/docs/images/category-matrix.webp" target="_blank" class="screenshot-link">
  <img src="/docs/images/category-matrix.webp" alt="ArtushVision AI stock agency category mapping matrix interface" width="100%" class="screenshot-img" loading="lazy">
</a>

---

## Maps and Reverse Geocoding

Accurate location data is critical for editorial and travel photography. ArtushVision AI uses real-world map data to prevent AI hallucinations.

* **Map Provider Selection:** Choose between OpenStreetMap or ArcGIS as your primary visual mapping engine.
* **Reverse Geocoding Logic:** The application automatically translates [GPS coordinates](/docs/geotagging-photos.html) (from camera EXIF, manual map assignment, reference files, or GPX tracks) into readable City, State, and Country names. This text is then fed to the AI to provide geographical context for keyword generation. See the full [GPS Geotagging Guide](/docs/geotagging-photos.html).
* **Language Preferences:** Set the preferred language for location names to ensure consistency in your metadata.

Go to `Top Menu` → `File` → `Settings` → `Map Settings`

<a href="/docs/images/maps-and-reverse-geocoding.webp" target="_blank" class="screenshot-link" style="max-width: 300px; margin: 20px 0;">
  <img src="/docs/images/maps-and-reverse-geocoding.webp" alt="ArtushVision AI mapping module and reverse geocoding configuration" style="width: 300px;" class="screenshot-img" loading="lazy">
</a>

---

## UI Color Customization and Theming

Personalize your workspace for maximum visual comfort during long editing sessions using the Advanced Color Palette Editor. You have full control over the visual feedback of the application in both Dark and Light modes.

* **Keyword Color Coding:** Assign custom colors to instantly distinguish between Original (loaded from file), AI-Generated, and Manually Edited keywords directly in the grid.
* **Interface Colors:** Freely adjust the colors of application backgrounds, input fields, buttons, and grid elements to reduce eye strain.
* **Validation Alerts:** Set specific error highlight colors that will instantly alert you whenever strict agency limits (such as maximum title length or keyword count) are exceeded.

Go to `Top Menu` → `File` → `Settings` → `Advanced Color Settings`

<a href="/docs/images/advanced-color-settings.webp" target="_blank" class="screenshot-link">
  <img src="/docs/images/advanced-color-settings.webp" alt="ArtushVision AI advanced color customization and visual UI themes panel" width="100%" class="screenshot-img" loading="lazy">
</a>

---

<h2 id="backup-and-data-safety">Complete System Backup and Migration</h2>

Protect your entire customized configuration or seamlessly migrate your workflow to a new workstation using the all-in-one Export Settings feature.

* **One-Click Export:** Instantly pack your custom AI profiles (prompts), CSV export templates, category matrices, and UI color preferences into a single, portable ZIP archive.
* **Vocabulary Preservation:** The backup safely includes your custom User Dictionary (`user_dict.txt`), ensuring your specialized microstock terminology and translated terms are never lost.
* **Seamless Restoration:** Use the Import Settings button on any computer to unpack your archive. The application will automatically restart and perfectly restore your fully customized environment in seconds.
* **Security in Mind:** Sensitive data such as your OpenRouter API key and local license activation are securely bundled, utilizing Windows DPAPI protection to keep your credentials safe during the transfer.

Go to `Top Menu` → `File` → `Settings` → `Configuration Management` → `Export Settings / Import Settings`

<a href="/docs/images/configuration-management.webp" target="_blank" class="screenshot-link" style="max-width: 400px; margin: 20px 0;">
  <img src="/docs/images/configuration-management.webp" alt="ArtushVision AI configuration backup manager and data migration tools" style="width: 400px;" class="screenshot-img" loading="lazy">
</a>

---

### Professional Workflow in 3 Steps:

1. **Define Your Workspace:** Adjust the UI and thumbnail sizes to match your hardware and visual comfort.
2. **Configure Translation Logic:** Set up your [CSV templates](#advanced-csv-template-editor) and [Category Matrix](#the-category-matrix) to automate agency-specific requirements.
3. **Calibrate AI and Maps:** Fine-tune frame extraction and geocoding to ensure the highest possible metadata accuracy.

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
