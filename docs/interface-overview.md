---
title: "Interface Overview, Image Grid & Batch Editing"
description: "Guide to the ArtushVision AI interface. Navigate the main image grid, top toolbars, smart filters, and batch editing panel for fast metadata management."
---

# ArtushVision AI Interface Overview

[← Back to ArtushVision AI Home](https://vision.artushfoto.eu)

**The Image Grid is the central workspace of ArtushVision AI. Designed to handle thousands of high-resolution assets without stuttering, it provides immediate visual feedback, advanced batch editing, and an intuitive drag-and-drop interface for your metadata.**

Instead of hiding data in complex side panels, **ArtushVision AI** displays the **Title**, **Description**, and **Keywords** directly below every image. This allows you to review and edit entire batches of photos at a single glance.

## Top Toolbar
This bar provides basic application control and triggers **AI metadata operations**:
*   **Profile & Absolute Priority AI Hint (Resizable Split):** Select an AI profile (e.g., *Standard Stock Photography*) to define the instructions given to the AI (click the Gear icon to open the Profile Editor), and enter optional **[Absolute Priority AI Hints](/docs/advanced-ai-prompting-profiles-variables.html#basic-and-contextual-variables)** (e.g., Latin names, specific animal species, obscure landmarks, or lesser-known objects) treated as unquestionable facts to eliminate hallucinations on images lacking GPS data. A draggable divider between the **Profile** dropdown and **AI Hint** input lets you widen either field on demand, and your preferred width ratio is remembered across restarts.
*   [**Run Cloud AI / Local AI:**](/docs/ai-metadata-generation-cloud-local-ollama.html) The main green (or blue/orange) button to start the AI analysis for the selected photos.
*   **Columns:** Quickly change the number of columns in the grid. The **Auto** option dynamically adjusts the grid to fit the window size.
*   **Speed:** Number of concurrent threads for Cloud AI (recommended 5-15). Determines how many photos are analyzed simultaneously.
*   **Sorting:** Allows you to sort photos by name (A-Z, Z-A) or by date taken (oldest / newest / modified).
*   **Flat View:** Displays all photos from all loaded folders in a single continuous list (hides folder separators).
*   *Note:* [**Backup (CSV / XMP / JPG)**](/docs/settings-configuration-customization.html#ai-and-video-tuning) toggles have moved to **File → Settings → Video and RAW** for a cleaner main toolbar; your chosen state is automatically remembered across restarts.

<a href="/docs/images/top-toolbar.webp" target="_blank" class="screenshot-link">
  <img src="/docs/images/top-toolbar.webp" alt="ArtushVision AI Top Toolbar - Profiles and AI Metadata Controls" width="100%" class="screenshot-img" loading="lazy">
</a>

## Filter & Search Bar
Tools for quick navigation and file selection within the current session:
*   **[Smart Search:](/docs/batch-operations-metadata-library-management.html)** Filter by text with **Aa (Case Sensitivity)** and **Target Selector**.
*   **Folder:** Filters the view to show only a specific loaded folder.
*   [**Status Filter:**](/docs/batch-operations-metadata-library-management.html#status-filtering-and-batch-selection) Shows photos based on their current status (All, Selected, Todo, Done, Modified, Corrupted, Exceeded limits, FTP status, etc.).
*   **Type:** Restricts the view to specific file formats (JPG, RAW, Video, TIFF, HEIC, webp).
*   **[Rating & Labels:](/docs/batch-operations-metadata-library-management.html#status-filtering-and-batch-selection)** Organize your workspace using **Star Ratings (1-5)**, **Color Labels**, and **Pick/Reject Flags** to quickly sort and identify your best shots.
*   **Search:** Full-text search. You can specify the target field (Everywhere, Title, Description, Keywords). Supports case sensitivity (Aa).
*   **Panel Toggles:** The rightmost buttons show/hide the side panels for *Rating* and *Batch Edit*.

<a href="/docs/images/filter-bar.webp" target="_blank" class="screenshot-link">
  <img src="/docs/images/filter-bar.webp" alt="ArtushVision AI Filter and Smart Search Bar Navigation" width="100%" class="screenshot-img" loading="lazy">
</a>

## Batch Edit Bar
The bottom slide-out bar allows for massive **bulk metadata operations** across the entire selection at once.
*   **Target (Dropdown):** Determines whether the edit affects the Title, Description, Keywords, or All fields.
*   **Add (+):** Appends the specified text to the beginning, end, or as a new tag to all selected items. *Supports dynamic variables* (e.g., `{DATE}`, `{FOLDER_NAME}`, `{C}` as a counter).
*   **Remove (-):** Deletes a specific word or phrase from all selected items.
*   **Replace (⇄):** Opens the text replacement dialog (supports Find Next / Replace All). Can be triggered by `Ctrl+H`.
*   **Categories:** Allows bulk assignment of up to 3 Master Categories (stock photography categories) with **Drag & Drop priority ordering (`1 → 2 → 3`)** and a live agency mapping preview (Adobe Stock, Shutterstock, Dreamstime).
*   **Clear All (×):** Completely erases the chosen fields for the selection.

<a href="/docs/images/toolbar-batch-edit.webp" target="_blank" class="screenshot-link">
  <img src="/docs/images/toolbar-batch-edit.webp" alt="ArtushVision AI Batch Edit Toolbar for Bulk Metadata Operations" width="100%" class="screenshot-img" loading="lazy">
</a>

## Main Image Grid
The core of the application. Each card in the grid represents a single file and allows direct **metadata editing**.

### Visual States and Indicators (Cards)
Photo cards change their background color based on their current state:
*   **Gray / White:** Default state, no unsaved changes.
*   **Yellow:** *Modified* - The photo contains unsaved edits.
*   **Green:** *Saved* - Metadata has been successfully saved to disk.
*   **Red:** *Error* - Validation error. The photo does not meet the minimum/maximum limits for characters or words (e.g., the title is too long).

### File Information Badges
Micro-badges may appear below the photo thumbnail, indicating file properties:
*   **[GPS:](/docs/geotagging-photos.html)** The file contains GPS coordinates.
*   **XMP:** An XMP sidecar file with metadata exists for this file.
*   **ORIG:** A backup of the original file exists (from a previous save).
*   **CSV:** Data for this file is recorded in a CSV backup.
*   **RAW** / **VIDEO:** Indicates special file formats.
*   **GETTY:** Keywords have been optimized for Getty Images ESP.
*   **CAT:** Master categories have been assigned to the photo. (Hover to see the list).
*   ⚠️ **N/A:** Corrupted or unreadable file.

### Grid Editing Features
*   **Keywords (Bubbles):** Can be added using the `+` button. They support **Drag & Drop** (moving and reordering), even for multi-selection (Ctrl+Click, Ctrl+A).
    *   *Blue bubble:* Word generated by AI.
    *   *Green bubble:* Word manually added by the user.
    *   *Gray/White bubble:* Original word loaded from the file.
*   **Text Fields (Title/Description):** Automatically monitor character limits. Typos are underlined (red wavy line).
*   **Smart Sync:** Typing a word into the Title/Description when multiple photos are selected will intelligently append the text to all selected cards in real-time.
*   **Quick Clear:** The cross (×) in the field header clears the content of that specific field for the current (or all selected) photos.
*   **Copy & Paste Tools (Clipboard Icon):** Located in the field header for quickly copying the Title, Description, Tags, and Categories. You can dynamically paste these copied elements into **multiple selected files at once** (batch paste) and choose exactly which fields you want to inject (e.g., copy the entire metadata layout but apply only the Title and Description to the target files).

<a href="/docs/images/grid--function-overview.webp" target="_blank" class="screenshot-link">
  <img src="/docs/images/grid--function-overview.webp" alt="ArtushVision AI Main Image Grid Workspace and Editing Features" width="100%" class="screenshot-img" loading="lazy">
</a>

### Rating & Flags
Available on a dedicated panel (or via keyboard shortcuts):
*   **Stars (1-5):** Written to XMP/IPTC (compatible with Lightroom/Zoner).
*   **Flag (Pick/Reject):** Used for quick culling (Green = Picked, Red = Rejected).
*   **Color Labels:** Assignment of basic color labels.

### Operations and Context Menu (Right-Click)
Right-clicking on a card in the grid opens a context menu:
*   **Copy / Paste Metadata (Ctrl+C / Ctrl+V):** Transfers all metadata, including tags, from one photo to another or to a bulk selection.
*   **Run AI for Selected / Save Selected (Ctrl+S):** Targeted execution of actions for the local selection.
*   **Clear Metadata:** Option to delete all metadata or specific fields (Title only, Tags only).
*   **Lowercase:** Converts the text in the fields to lowercase letters.
*   **Rename File (F2):** Supports advanced batch renaming with variables (e.g., `{N}_{C}`).
*   **Copy / Move / Delete:** System file operations (including moving associated .xmp sidecar files).
*   **[Assign / Edit / Remove GPS & Show EXIF / Map:](/docs/geotagging-photos.html)** Displays detailed technical data or opens the interactive [GPS Geotagging Picker](/docs/geotagging-photos.html) to assign coordinates manually, import GPS from a reference photo/video, sync from GPX/GoPro tracks, or strip GPS data.
*   **Getty Optimizer / Export CSV:** Advanced export features.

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
