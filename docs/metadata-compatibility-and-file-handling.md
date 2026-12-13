---
title: "Bi-directional Metadata Synchronization for Adobe Lightroom"
description: "Ensure seamless bi-directional metadata synchronization with Adobe Lightroom, Zoner Photo Studio, and digiKam using ArtushVision AI's XMP sidecar workflow."
---

# Metadata Compatibility and File Handling in ArtushVision AI

[← Back to ArtushVision AI Home](https://vision.artushfoto.eu)

**ArtushVision AI utilizes the industry-standard ExifTool for reading and writing metadata. To ensure seamless bi-directional synchronization with the most popular photo editors and file managers, the application writes information in parallel across multiple metadata standards (XMP, IPTC, and EXIF).**

The application is fully compatible out-of-the-box with software such as **Adobe Lightroom, Zoner Photo Studio, digiKam, ACDSee**, and native **Windows Explorer**.

---

## Native Video Metadata Workflow

Version 1.20 brings native metadata management to stock videographers.

### Lossless MP4 & MOV Direct Injection

**Lossless Video Metadata**: Write titles, descriptions, copyright, and keywords directly into video containers without **re-encoding**. Supported stock agencies will read them automatically, exactly like photos.

* **Fast Processing:** Metadata is written without re-rendering the video.
* **Zero Quality Loss:** Video and audio streams are not re-encoded during metadata injection.
* **Professional Metadata Support:** Writes supported QuickTime metadata and embedded XMP metadata for professional stock workflows.

**No CSV Needed:** Some leading stock agencies read metadata directly from video files upon upload, eliminating the need to prepare and upload sidecar CSV sheets. **AdobeStock, qHero Istock Getty ESP, Dreamstime, Pond5**

### Flexible Video Metadata Storage Modes (Settings)

In **Settings → Video metadata storage**, you can choose how metadata is saved for **MP4 and MOV** files:

* **Video + XMP sidecar (recommended):** Writes metadata directly into the video file for Adobe and stock agencies **and** simultaneously saves a synchronized `.xmp` sidecar for Zoner Photo Studio and other photo managers.
* **Video only (no `.xmp`):** Embeds metadata directly into the video file without creating sidecar files—keeps folders clean for Adobe Bridge, Premiere Pro, and stock agencies.
* **XMP sidecar only:** Saves metadata strictly to an external `.xmp` sidecar file next to the video, leaving the binary video file completely untouched.

---

## Core Text Metadata Synchronization

When saving text information, the data is synchronously written into both the modern XMP and the legacy IPTC standards to ensure older systems and stock agencies read them perfectly.

* **Universal Title and Description:** Titles are written into `XMP-dc:Title`, `IPTC:ObjectName`, `XMP-photoshop:Headline`, and `XPTitle` (for Windows). Descriptions map directly to `XMP-dc:Description`, `IPTC:Caption-Abstract`, and `XPComment`.
* **Smart Keyword Management:** Tags are distributed to `XMP-dc:Subject`, `IPTC:Keywords`, and Lightroom's specific `XMP-lr:HierarchicalSubject`. The application automatically deduplicates words and strips empty tags during both reading and writing processes.

---

## Ratings, Flags, and Color Labels Synchronization

Every photo management software historically uses slightly different tags for organization. ArtushVision AI bridges these gaps and ensures your sorting logic is never lost.

* **Universal Star Ratings (1–5):** The app reads ratings in multiple formats and writes them to all supported standards simultaneously. This includes Adobe Lightroom (`XMP-xmp:Rating`), Zoner Photo Studio (`XMP-znr:Rating`), ACDSee, and Windows Explorer (`MicrosoftPhoto:Rating`, which is automatically translated from the 1-99 scale to 1-5 stars).
* **Pick and Reject Flags:** Flags are highly dependent on specific software ecosystems. ArtushVision AI fully supports the two main ones: Adobe Lightroom (`XMP-xmpDM:Pick` and `XMP-xmpDM:Good`) and digiKam (`XMP-digiKam:PickLabel`).
* **Color Labels:** Colors (Red, Yellow, Green, Blue, Purple) are saved as standard text strings (`XMP-xmp:Label`) and simultaneously converted to numerical priority (`XMP-photoshop:Urgency`) for legacy software compatibility.

---

## File Handling and XMP Sidecar Strategy

* **Non-Destructive RAW & Configurable Video Metadata:** To guarantee maximum safety of your original camera RAW files (CR2, NEF, ARW, DNG), the application stores RAW metadata in adjacent `.xmp` sidecar files. For videos (MP4, MOV), you can choose in **Settings** between **Video + XMP sidecar (default)**, **Video only**, or **XMP sidecar only**.
* **XMP Naming Conventions:** ArtushVision AI fully supports and reads both recognized naming standards: the basic standard (`filename.xmp`) and Adobe Lightroom's extended standard (`filename.CR2.xmp`). When creating a new XMP file, existing EXIF data is automatically copied from the original RAW/Video to prevent technical data loss.
* **Direct JPG, TIFF, and webp Writing:** Standard image formats receive metadata directly into the file to prevent data fragmentation. If a legacy XMP sidecar already exists for a JPG, the app automatically merges it, renames it, and archives it to prevent future loading collisions. (You can edit these templates in the [Advanced CSV Template Editor](/docs/settings-configuration-customization.html#advanced-csv-template-editor).)

---

## ArtushVision AI Specific Metadata Fields

The application stores its internal tracking data in standard text fields so it remains readable and persistent even in other editors.

* **FTP Upload History:** The list of stock agencies where a photo was successfully uploaded is safely stored in the `IPTC:TransmissionReference` and `XMP-photoshop:TransmissionReference` fields.
* **Category Mapping:** Selected agency categories are saved into supplemental fields (`XMP-photoshop:SupplementalCategories` and `IPTC:SuppCategory`).
* **Internal Flags:** System flags (e.g., AI Generated, Editorial, Mature) are embedded into `IPTC:SpecialInstructions` and `XMP-photoshop:Instructions` using a safe bracket format.
* **Keyword Order Preservation:** The `XMP-artush:KeywordOrder` tag is a custom metadata field engineered specifically for ArtushVision to prevent Adobe Lightroom from destroying your keyword sequence by auto-sorting them alphabetically. Because keyword order is crucial for stock photography SEO, this tag automatically backs up the active sequence as a comma-separated string upon every single save in ArtushVision, ensuring any newly adjusted order is immediately updated. If your keywords get alphabetized during a Lightroom export, the **Restore original keyword order after LR export** feature reads this tag to restore the exact positions, while safely appending any newly added keywords to the end of the list.

---

## Visual Status Badges and File Management

Keep track of your technical data and backup states without ever opening a properties dialog. ArtushVision AI displays small informational micro-badges directly on your image thumbnails in both the grid and detail views.

* **File Type and Geolocation:** Instantly identify special media types with dedicated **RAW** and **VIDEO** badges, or see if a file contains embedded coordinates with the **GPS** badge.
* **Backup Trackers:** Know your data is safe at a glance. The application highlights files that have a dedicated **XMP** sidecar, an original backup file (**ORIG**), or are safely backed up in a spreadsheet (**CSV**).
* **Distribution and AI Tags:** Track your workflow visually. The **CAT** badge indicates successfully mapped categories, the **GETTY** badge highlights optimized terms, and tiny agency micro-badges (e.g., S, A, F) show your complete FTP upload history.

<a href="/docs/images/badges.webp" target="_blank" class="screenshot-link" style="max-width: 600px; margin: 20px 0;">
  <img src="/docs/images/badges.webp" alt="ArtushVision AI visual status badges on image thumbnails" loading="lazy" style="width: 600px;" class="screenshot-img">
</a>

---

## Seamless Integration with Adobe Lightroom and Other Managers

Keep your master catalog perfectly in sync. ArtushVision AI writes all tags and edits into industry-standard XMP sidecars, ensuring your non-destructive workflow remains intact.

* **Non-Destructive XMP Workflow:** All metadata edits are safely stored in external sidecar files, keeping your original RAW assets completely untouched.
* **Two-Way Synchronization:** Made changes directly in Lightroom or other software? No problem. To pull external edits (like new ratings, color labels, or descriptions) back into ArtushVision AI, simply select the affected photos in the grid, right-click, and choose **Restore original from disk**. Alternatively, you can click **Refresh from Disk** in the Detail window or just reload the entire folder.
* **Restore Original Keyword Order:** Adobe Lightroom often reshuffles or alphabetizes your keyword lists when metadata is synced or exported. ArtushVision AI automatically saves your custom optimized tag order inside `XMP-artush:KeywordOrder`. Simply right-click the selected photos in the main grid and choose **Restore keywords and order after LR Export** to automatically sort them back. Any new keywords you manually added in Lightroom in the meantime are safely preserved and appended to the very end of the list.
* **Instant Catalog Synchronization:** To apply your AI-generated keywords and edits back to your master catalog, simply select the modified photos in your software's grid and reload the metadata:
  * **Adobe Lightroom:** Right-click the selected assets and choose **Metadata > Read Metadata from Files**.
  * **Capture One:** Right-click the selected assets and choose **Load Metadata**.
  * **digiKam:** Select the assets, go to the top menu **Item**, and choose **Read Metadata from File**.

<a href="/docs/images/lightroom-metadata.webp" target="_blank" class="screenshot-link" style="max-width: 100%; margin: 20px 0;">
  <img src="/docs/images/lightroom-metadata.webp" alt="ArtushVision AI - Syncing and reading metadata from Adobe Lightroom" loading="lazy" style="width: 100%;" class="screenshot-img">
</a>

*ArtushVision AI - Universal XMP Support: Fits Seamlessly Into Your Existing Ecosystem.*

## Deep IPTC/XMP Location Mapping & Lightroom Classic Compatibility
A common frustration among photographers is assigning GPS coordinates only to find that **Adobe Lightroom Classic** leaves text fields (*City, State/Province, Country, ISO Code*) completely blank.
### Why Lightroom Doesn't Auto-Fill Location Names from GPS
Unlike basic map viewers, Lightroom Classic **does not perform reverse geocoding** to auto-populate text fields from raw GPS coordinates. Lightroom requires explicit metadata tags mapped into specific Adobe and IPTC schemas.
### How ArtushVision AI Solves This Automatically
Whenever you [assign GPS coordinates](/docs/geotagging-photos.html) (manually on the map, by dragging a reference photo/video, or via GPX / GoPro tracks), ArtushVision AI automatically queries authoritative geographic databases and embeds the complete standardized hierarchy into photo headers, XMP sidecars, and MP4/MOV video XMP packets:
| Location Element | Embedded Metadata Standard | Lightroom Field |
| :--- | :--- | :--- |
| **City** | `photoshop:City`, `iptc:City` | City |
| **State / Province** | `photoshop:State`, `iptc:Province-State` | State / Province |
| **Country** | `photoshop:Country`, `iptc:Country` | Country |
| **ISO Country Code** | `iptc:Country-PrimaryLocationCode`, `XMP-iptcCore:CountryCode` | ISO Country Code (e.g. `US`, `CZ`) |
| **Sublocation / POI** | `iptc:Sub-Location`, `XMP-iptcCore:Location` | Sublocation |
> [!TIP]
> **Lightroom Catalog Refresh:** If you have already imported your photos into Lightroom Classic before tagging them in ArtushVision AI, simply select the images in Lightroom and press **`Ctrl + Alt + Shift + D`** (or choose **Metadata → Read Metadata from File**). All location fields, coordinates, and pins will populate instantly in the Lightroom Metadata and Map modules.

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
