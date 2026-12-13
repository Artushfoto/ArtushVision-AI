---
title: "Batch Metadata Operations & Bulk Editing"
description: "Manage thousands of photos with ArtushVision AI batch tools. Bulk edit metadata, SEO batch rename files, and run global search & replace effortlessly."
---

# Batch Operations & Bulk Metadata Editing in ArtushVision AI

[← Back to ArtushVision AI Home](https://vision.artushfoto.eu)

**Managing thousands of assets requires more than just AI—it requires powerful batch processing tools. ArtushVision AI provides a suite of bulk operations designed to modify, rename, and organize your entire photography library with a few clicks.**

Efficiency in professional photography workflows is built on the ability to apply changes across large datasets simultaneously. Whether you need to fix a recurring typo in your EXIF data or rename a day's worth of shooting, these batch editing tools ensure consistency across your project.

The Batch Panel allows for lightning-fast modification of metadata across multiple selected photos at once. For any batch action to take place, the photos must be **selected** (e.g., using `Ctrl+A`, `Shift+Click`, or `Ctrl+Click`) and must be **visible** (i.e., not hidden by any currently active filter).

<a href="images/batch-operations-panel.webp" target="_blank" class="screenshot-link" title="Enlarge ArtushVision AI Batch Operations Panel">
  <img src="images/batch-operations-panel.webp" alt="ArtushVision AI - Batch Operations panel and bulk metadata editing dialog" width="100%" class="screenshot-img" loading="lazy">
</a>

---

## Global Metadata Search and Replace (Ctrl+H)
The Global Search and Replace tool is a powerful engine for fixing metadata errors or updating EXIF information across your entire loaded project.

* **Targeted Manipulation:** Choose exactly which fields to affect—Title, Description, Keywords, or all of them at once.
* **Case Sensitivity:** Toggle between case-sensitive or insensitive matching to ensure precise string replacement.
* **Bulk Correction:** Ideal for updating brand names, fixing recurring spelling mistakes, or changing specific terminology across thousands of stock photography assets instantly.

---

## Smart Bulk Metadata Actions
Beyond simple text replacement, ArtushVision AI offers dedicated batch actions for structured metadata manipulation.

* **Bulk Add/Append:** Add specific keywords or phrases to the beginning or end of your existing metadata without disturbing the current content.
* **Bulk Remove:** Strip specific words or unwanted tags from hundreds of files in one operation.
* **Replace All:** Completely overwrite specific fields for a selected batch, useful when correcting whole sessions with new AI-generated or manual stock photo data.

---

## Dynamic Batch File Rename, SEO Naming & Save as Copy
Organization—and web search visibility—starts with consistent file naming. The Batch Rename and Single Rename tools use a dynamic variable system to build clean filenames directly from your metadata.

* **Quick Variable Menu (`{ } ▾`):** Insert dynamic placeholders with one click—including `{SMART_SEO}` (compact local SEO without filler words + location), `{AI_SLUG}` (AI-generated SEO slug from Description), `{TITLE}`, `{SEO_TITLE}`, `{DESC}`, `{SEO_DESC}`, `{ORIG}` (original filename), `{N}` (base name), `{C}` (counter), and EXIF date/time tokens (`{YYYY}-{MM}-{DD}`, `{YYYY}`, `{MM}`, `{DD}`, `{HH}`, `{mm}`, `{SS}`).
* **Smart SEO Mode & Built-in Presets (`Smart SEO Web (Compact)` & `SEO Web (Title)`):** Enable **SEO Web Format** (with an optional max character length) and **Smart SEO** to automatically strip filler words (*scenic, view, majestic, cascading, below…*) and enrich missing locations from Description or GPS/GEO metadata—100% locally, offline, and free.
* **On-Demand `AI SEO (Description)`:** Click **`AI SEO (Description)`** in Batch Rename (or **`AI SEO`** in Single Rename / `F2`) to generate punchy 4–6 word SEO filenames from your Description and Title. It automatically respects your active AI configuration—running via **Cloud OpenRouter**, **Hybrid**, or **100% private Local / Enhanced Local Ollama**—and caches generated slugs for the session so Web Export can reuse them instantly.
* **1-Click `Smart SEO` & `AI SEO` (Single Rename / `F2`):** When renaming an individual photo from the grid or Detail Window, click **`Smart SEO`** for an instant local compact filename or **`AI SEO`** for an AI-condensed slug from Description + Title.
* **Save as Copy (Keep Originals Untouched):** Enable **Save as copy** to create renamed copies in the **same folder**, a **subfolder**, or a **custom folder**, leaving your original files and sidecars completely unchanged.
* **Safe Undo & Redo (`Ctrl+Z` / `Ctrl+Y`):** Renamed a single file or an entire batch by mistake? Press **`Ctrl+Z`** to safely revert the files—together with their matching `.xmp` sidecars and CSV backups—back to their previous names, or **`Ctrl+Y`** to re-apply the rename.
* **Automatic Duplicate Numbering & Live Preview:** Preview the exact resulting filenames (including character count) before committing changes. If multiple photos share the same generated name, automatic numbering prevents overwrites.

<a href="images/web-export-dialog.webp" target="_blank" class="screenshot-link" title="Enlarge ArtushVision AI Advanced Batch Rename Dialog">
  <img src="images/web-export-dialog.webp" alt="ArtushVision AI - Advanced Batch Rename dialog with SEO Web (Title) preset, dynamic variables menu, Save as copy option, and live preview" width="100%" class="screenshot-img" loading="lazy">
</a>

> **Need format conversion & resizing too?** For exporting photos directly to **WebP, AVIF, JPEG, or PNG** with web resizing, sRGB conversion, and privacy-safe metadata profiles, see **[Export for Web & Format Conversion](/docs/web-export-format-conversion.html)**.

---

## Synchronized File & Sidecar Operations
Moving or deleting professional assets is risky if sidecar files are left behind. ArtushVision AI handles file management with "linked" logic.

* **Sidecar Synchronization:** When you Move or Copy a file within the application, it automatically brings along all associated `.xmp` sidecar files.
* **Safe Deletion:** Deleting an asset through the application ensures that the primary file and all its metadata sidecars are removed together, preventing "ghost" metadata files from cluttering your folders.
* **Folder Structure Integrity:** Maintain your organizational hierarchy while performing mass file migrations across different drives.

---

## Status Filtering and Batch Selection
To perform operations effectively, you must first isolate the right files. The Filter Bar works in tandem with [Batch Operations](batch-operations-metadata-library-management.md).

* **Workflow Filtering:** Quickly select only files marked as Modified or Error to apply batch fixes.
* **Quality Control Filters:** Isolate files that have "Exceeded Limits" (e.g., too many keywords for Getty Images) and use batch actions to trim them down to compliance.
* **Selection Tools:** Use standard keyboard shortcuts (Shift+Click for ranges, Ctrl+A for all) to define the scope of your batch operation instantly.

  **Using Smart Filters in ArtushVision AI**

  <video src="video/smart-filters.mp4" width="100%" autoplay loop muted playsinline title="ArtushVision AI - Smart Filters for Workflow and Metadata Quality Control">
    ArtushVision AI - Smart Filter Function for batch editing.
  </video>
  <p><a href="video/smart-filters.mp4" target="_blank" style="font-size: 0.9em;">Watch tutorial: How to use Smart Filters in ArtushVision AI (full size)</a></p>

  ---

## Target Selection (Where the change should happen)
Before running an operation, use the **"Batch Edit: / Target:"** dropdown to choose which field the action applies to:
* **Everywhere** – The action is applied to Title, Description, and Keywords simultaneously.
* **Title** – Changes only the Title.
* **Description** – Changes only the Description.
* **Keywords** – Changes only the Keywords. *For keywords, smart formatting, deduplication, and whole-word matching (tags) are applied automatically.*

---

## Available Batch Actions

### Add Text (+ Add)
Used to bulk insert new text into the selected photos.
* **How it works:** You type the text into the input field and click the `+ Add` button.
* The app will ask you where you want to insert the text: **At the beginning** or **At the end**.
* *For Keywords:* The app automatically checks if the word is already present in the photo. It prevents duplicates and smartly inserts the text separated by a comma.

### Remove Text (- Remove)
Removes the specified text from all selected photos.
* *For text fields (Title/Description):* Removes the specific text string (e.g., "and son").
* *For Keywords:* If you enter words to remove (multiple words separated by commas are supported), the app reliably deletes the entire matching tags regardless of case sensitivity, and cleans up the formatting (commas) afterwards.

### ⇄ Replace (Ctrl+H)
Opens a dialog for advanced bulk text replacement.
* In the **Find:** field, type what you want to change.
* In the **Replace with:** field, type the new value.
* You can check **Case Sensitive**.
* **Replace All:** Applies the change immediately across all selected photos.
* **Replace Next / Find Next:** Allows you to go through the selected photos sequentially and replace words one by one with immediate visual feedback.
* *Alternative Quick Syntax:* You can also type `old word -> new word` directly into the main input field in the panel and click `⇄ Replace`.

**Using Batch Operations in ArtushVision AI**

<video src="video/batch-operations.mp4" width="100%" autoplay loop muted playsinline title="ArtushVision AI - Batch Operations and Bulk Text Replacement Tutorial">
  ArtushVision AI - Batch Operation and Metadata Replacement overview.
</video>
<p><a href="video/batch-operations.mp4" target="_blank" style="font-size: 0.9em;">Watch tutorial: How to use Batch Operations and Bulk Text Replacement (full size)</a></p>

### ⌫ Clear Field
Completely and permanently deletes the content **only for the currently selected target** (e.g., clears only Descriptions for all selected photos, leaving Title and Keywords untouched).

### × Clear All
An extremely powerful function that absolutely wipes all descriptive metadata – **Title, Description, and Keywords** simultaneously for the selected photos. Furthermore, it completely clears the internal AI cache for that photo. Technical EXIF data and capture dates naturally remain intact.

### Categories
Used to batch assign microstock categories to selected photos.
* You can assign a maximum of **3 categories**.
* Also allows you to batch change **Country** info or content properties (Editorial, Illustration).
* *Tip:* If you leave `<Keep existing>` selected, that specific property (e.g., Country) will remain unchanged for the individual photos during the batch edit.

---

## Dynamic Variables for Automation
In the input field for `Add` and `Replace`, you can use smart text variables that the app replaces with real data for each photo on the fly. This is excellent for workflow automation!

Available variables:
* `{DATE}` – Inserts today's date (e.g., 14.02.2026).
* `{ORIG_DATE}` – Inserts the original capture date of the photo.
* `{FOLDER_NAME}` – Inserts the name of the folder where the photo is currently located.
* `{ORIG_FILENAME}` – Inserts the original filename (without extension).

**Counter Variables (Numbering):**
* `{C}` – Inserts a number starting from 1 that increases with each subsequent photo (1, 2, 3...).
* `{CC}`, `{CCC}`, etc. – The number of `C`s determines the number of zero-padded digits (e.g., `{CCC}` generates `001`, `002`).
* `{C-5}` – Adding `-X` sets the starting number for the counter. For example, `{CC-10}` will generate `10`, `11`, `12`.

### Example in Practice:
If you choose the Title field and enter the following text to bulk add:
`Vacation in {FOLDER_NAME} {ORIG_DATE} - Photo {CC-1}`

The result on individual photos will be e.g.:
1. *Vacation in Croatia 12.08.2025 - Photo 01*
2. *Vacation in Croatia 13.08.2025 - Photo 02*

---

## Useful Tips for Bulk Editing
1. **Safe Undo:** Every batch action (including Clear All) creates a restore point. If you make a mistake, simply press the `↶ Undo` button (or `Ctrl+Z`), and all EXIF data will revert to its original state.
2. **Combining with Filters:** Batch operations respect filters! If you filter photos `With Rating 5 ★` at the top, then press `Ctrl+A` and `+ Add`, the text will be added ONLY to those 5-star photos. The others in the folder remain untouched.
3. **Colors (Word Sources):** If you batch add text via this panel, the system correctly recognizes it as *Manually added* and colors it accordingly (green), while the original text keeps its original color.

---

### Professional Workflow in 3 Steps:
1. **Filter Your Scope:** Use the status and search filters to isolate the assets you need to modify.
2. **Launch Action:** Press Ctrl+H for search and replace, or use the right-click context menu for Batch Rename and Smart Actions.
3. **Verify and Save:** Review the changes in the grid and click Save All to commit the new metadata and filenames to your storage.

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
*ArtushVision AI - High-performance library management and precision for professional photography workflows.*
