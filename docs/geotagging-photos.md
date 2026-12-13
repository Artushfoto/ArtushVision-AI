---
title: "GPS Geotagging for Photos & Videos: Manual Map, GoPro/File Import & GPX Track Sync"
description: "Learn how to geotag photos and MP4/MOV videos in ArtushVision AI. Assign GPS coordinates manually on the map, import GPS by dragging a reference GoPro/drone/phone file, or auto-sync entire shoots from GPX tracks and GoPro GPMF telemetry."
---

# Simple Geotagging for Photos & Videos: Manual Map, File Import & GPX Track Sync

[← Back to ArtushVision AI Home](https://vision.artushfoto.eu)

ArtushVision AI includes a complete, non-destructive **GPS geotagging workstation** for both **photographs (JPEG, RAW, HEIC, PNG, WebP, TIFF)** and **videos (MP4, MOV, M4V)**. Whether your camera has no built-in GPS, you edited a GoPro or drone clip and lost its original coordinates, or you want to time-sync an entire shoot from a GPX track or smartphone photos, you can assign, inspect, copy, or strip GPS metadata in seconds — and immediately feed verified geographical context into AI keywording and SEO scoring.

---

<a id="-interactive-gps-assignment--instant-geo-verification"></a>
## 📍 Interactive GPS Assignment, Preview Panel & Fast Stepping

Launch the interactive GPS Map Picker from the **Grid context menu** (`📍 Assign GPS coordinates...` / `✏ Edit GPS coordinates...`) or directly from the **Photo Detail window** (`📍 Add GPS` / `✏ Edit GPS`):

* **Interactive Map & Street View Verification:**  
  Locate any spot using instant place search, clicking anywhere on the map, dragging the marker pin, or entering exact latitude/longitude coordinates. Toggle between **Google Maps (Hybrid, Satellite, Roadmap)** and **OpenStreetMap** layers, and click **`👁️ Street View`** to open a 360° panorama in your browser for visual confirmation before applying.

* **Single-File Preview Panel, `◀ / ▶` Arrows & `Apply & Next ▶`:**  
  When geotagging files one by one, a compact left preview panel shows the current photo or video thumbnail (double-click to open in your system viewer), filename, capture date, and live GPS status badge. Step smoothly across your folder with **`◀ / ▶`** (or **`PageUp` / `PageDown`** / **`Alt+←` / `Alt+→`**) **without closing or reloading the map**:
  * If the next file already has GPS, the map flies directly to its pin.
  * If the next file has no GPS, the map stays zoomed in on your current area and hides the pin so you can drop the next pin in one click.
  * Click **`Apply & Next ▶`** to assign coordinates to the current file and jump straight to the next one.

* **Smart Viewport & Window Memory:**  
  The GPS Picker remembers both its window geometry and your **last used map center and zoom level** across sessions — so when opening a photo without GPS, the map immediately opens over the city or region you were just working on instead of resetting to a distant country view.

* **Instant Live GPS in AI Keywording (No Save Required First):**  
  Newly assigned (or removed) GPS coordinates are immediately visible to all AI engines (Cloud, Local Ollama, Hybrid, Enhanced Local) and to the **Geo Filter** right in memory — you don't have to write metadata to disk before generating location-accurate titles, descriptions, and keywords.

* **Why Add GPS (Geo Filter & Microstock SEO Relevance):**  
  Adding GPS provides concrete **Geographical Evidence** for the ArtushVision AI decision pipeline:
  1. Countries, cities, states, regions, and nearby landmarks/POIs matching the coordinates are instantly verified as **geo-confirmed (green bubbles)**.
  2. Confirmed location terms receive top priority in SEO and KWQ scoring and are protected against accidental demotion during keyword sorting.
  3. Missing IPTC/XMP geographic fields (**Country**, **Country Code**, **State**, **City**, **Sublocation**) can be populated automatically while preserving your manual edits.

Right mouse click - `Assign GPS coordinates`

  <a href="images/gps-manual-asignment.webp" target="_blank" class="screenshot-link">
  <img src="images/gps-manual-asignment.webp" alt="ArtushVision AI Interactive GPS Assignment" width="100%" class="screenshot-img" loading="lazy">
</a>
<div style="height: 15px;"></div>

---

## 📂 Import GPS from Reference Photo or Video (Drag & Drop)

Edited a GoPro, drone, or smartphone video and lost its GPS metadata during export? Or took a reference shot on your phone while shooting with a mirrorless camera without GPS? You don't have to hunt for the spot on the map:

* **`From File...` Button & Direct Drag & Drop:**  
  In **Manual GPS** mode, click **`From File...`** in the top bar or simply **drag and drop** any reference photo or video directly onto the GPS Picker window (supports `.jpg`, `.heic`, RAW, `.xmp`, `.mp4`, `.mov`, `.360`, including original **GoPro GPMF telemetry videos**).
* **Instant Pin Placement & Original Capture Date Editor:**  
  ArtushVision AI extracts the exact GPS coordinates in the background (with full ExifTool embedded telemetry support and safe handling of companion `.xmp` sidecars from editors like Zoner Studio or Lightroom), flies the map to the exact spot, drops the pin, and prefills latitude and longitude for instant confirmation. Alongside the **Copy capture date** field and calendar button (blank by default so you never overwrite a date by accident), the footer displays the current date and time stored in the active file (`In file: DD.MM.YYYY HH:MM`). When importing a reference file containing an original capture date (`DateTimeOriginal` / `MediaCreateDate`), the date prefills automatically—perfect for restoring the real shooting date on videos exported from Premiere or DaVinci Resolve. You can also type any custom date directly (`22.6.2026`, `2026-06-22`, or `06/22/2026`) or pick it from the calendar popup (even in **date-only** mode without altering existing GPS).
* **Copy & Paste GPS Between Files:**  
  You can also copy metadata (including GPS and geographic location fields) from any geotagged photo or video in either the **Grid** or **Detail** window and paste **GPS Coordinates** selectively onto one or more target files — even onto files whose incorrect GPS you just cleared.

---

<a id="automatic-gpx-track-geotagging--time-synchronization"></a>
## 📈 Automatic GPX Track Geotagging & GoPro / Phone Media Tracks

Reconstruct the exact geographical positions of entire photo or video sessions automatically from GPS track logs — **or build a GPS track directly from your GoPro videos and smartphone photos**:

* **Unified GPX Mode in GPS Picker:**  
  Switch the mode toggle from **`📍 Manual GPS`** to **`📈 GPX Track`**. Click **`Select GPX file...`** to load standard GPX tracks (v1.0 & v1.1) with elevation and UTC timestamps, rendering the full route polyline on the interactive map.

* **Build a GPS Track from GoPro Videos or Phone Photos (`From Photos / Videos...`):**  
  Forgot to run a GPX tracker app? Click **`From Photos / Videos...`** (or drag multiple geotagged photos/videos onto the dialog) to automatically assemble a time-ordered GPS track from:
  * **GoPro GPMF Telemetry Videos (`.mp4` / `.360`):** Extracts the continuous embedded GPS track (smartly sampled to ~1 point/sec) straight from your raw action-cam clips.
  * **Smartphone Reference Photos & Videos:** Combines timestamps and coordinates from phone snapshots taken along your walk or trip into a single interpolatable track for your main DSLR/mirrorless camera batch.

* **High-Precision Time-Matching Algorithm:**  
  Photos are matched to the track by synchronizing capture timestamps with recorded trackpoints using a binary search (`bisect`) engine with sub-second linear position and elevation interpolation.

* **Camera Clock Drift & Time Zone Correction:**  
  Cameras often have clocks set to local daylight saving time without UTC offsets or drift by several seconds/minutes. The GPX panel includes:
  * **Camera Time Zone Selector:** Full offset range from `UTC-12:00` to `UTC+14:00` with automatic system timezone detection.
  * **Clock Drift Fine-Tuning:** Exact drift adjustment in seconds (`+/-` seconds).

* **Smart Gap Protection (No False Positions):**  
  To prevent erroneous interpolated positions across tracking pauses (flights, tunnels, indoor breaks, vehicle drives), the engine enforces:
  * **Max Time Gap:** Adjustable threshold (e.g., 5 min) beyond which timestamps are rejected instead of blindly interpolated.
  * **Max Distance Jump:** Filters out GPS telemetry spikes and teleportation artifacts.
  * **Quality Categorization:** Matches are classified into **MATCHED** (reliable), **UNCERTAIN** (borderline), and **UNMATCHED**, with an optional checkbox to include or exclude uncertain points.

* **Visual Map Inspection of Matched Locations:**  
  Before committing metadata, all matched files appear as interactive marker pins along the GPX polyline on Leaflet/Google Maps. Click any pin to zoom in and inspect filename, timestamp offset, and match status.

---

<a id="camera-clock-drift-calculator--reference-photo-sync"></a>
## ⏱️ Camera Clock Drift Calculator & Reference Photo Sync

Eliminate the headache of synchronizing out-of-sync camera clocks with GPX tracks:
* **Reference Photo Method (Artush GPX Tracker):**  
  Take a single photo of your smartphone screen displaying your GPS tracking app (such as the free companion [Artush GPX Tracker](https://gpxtracker.artushfoto.eu)). In the GPS dialog, open the **Time Offset Calculator**, type in the time visible on the phone screen, and the engine automatically computes the exact second-accurate clock drift.
* **Sub-Second Accuracy:** Photos are matched to your GPX route with sub-second precision, accounting for local daylight saving time and camera drift.

  <a href="images/time-sync-in-artushvision-ai.webp" target="_blank" class="screenshot-link">
  <img src="images/time-sync-in-artushvision-ai.webp" alt="ArtushVision AI Camera Clock Drift Calculator & Reference Photo Sync" width="100%" class="screenshot-img" loading="lazy">
</a>
<div style="height: 15px;"></div>

---

## 🗂️ Batch GPS Assignment, Scrollable Selection Ribbon & Protection Lock

Geotagging dozens or hundreds of photos and videos in bulk is fast, clear, and strictly non-destructive:

* **Vertical Scrollable Batch Ribbon (In Your Exact Selection Order):**  
  When multiple files are selected in the grid and you choose **`📍 Assign GPS coordinates to selection...`**, the left panel switches from single-photo stepping into a **vertical scrollable thumbnail ribbon** displaying your selected files in the exact order you selected them — with no misleading Next/Previous arrows. Each card displays a color-coded status badge (**`✓ No GPS (will be assigned)`**, **`🔒 Protected (already has GPS)`**, or **`GPS removed (skipped)`**), and double-clicking any card opens the file in your system viewer.

* **Strict GPS Protection Lock (Zero Accidental Overwrites):**  
  To protect valuable camera originals, bulk operations enforce a strict two-tier protection lock:
  * **Existing GPS Protected:** Any file with existing GPS coordinates (from camera EXIF, manual placement, or previous GPX runs) is **strictly locked and skipped**.
  * **Explicitly Cleared State Respected:** If coordinates were previously removed by the user, bulk operations respect that choice and will not re-tag the file.
  * The top banner clearly summarizes **`Selected`**, **`Eligible (without GPS)`**, and **`Skipped (already has GPS)`** counts.

* **Direct Video XMP Parity (MP4 / MOV):**  
  Just like photographs, videos receive full GPS and IPTC/XMP location metadata (`exif:GPSLatitude`, `exif:GPSLongitude`, `exif:GPSAltitude`, `photoshop:Country`, `State`, `City`, `Iptc4xmpCore:Location` & `CountryCode`) written cleanly inside the MP4/MOV XMP packet (or to an `.xmp` sidecar if you prefer sidecar mode) without re-encoding.

* **Efficient Single-Call Reverse Geocoding:**  
  When applying GPS to dozens or hundreds of files simultaneously, ArtushVision AI performs a single reverse-geocoding lookup (or ~1 km spatial clustering for GPX tracks) to populate missing **Country** and **City** fields without redundant network calls, while preserving existing user metadata.

* **Full Undo / Redo (`Ctrl+Z` / `Ctrl+Y`):**  
  Both single and bulk GPS operations (manual assignment, file import, GPX geotagging, or GPS removal) are fully integrated into the global Undo stack. Pressing **`Ctrl+Z`** immediately restores all original metadata, geo caches, and SEO scores atomically.

---

## 🔒 GPS Removal & Privacy Anonymization

For sensitive commercial shoots, private residential locations, or protected wildlife habitats, you can strip GPS coordinates cleanly:
* **1-Click Location Removal:** Right-click any file or multi-file selection in the grid and choose **`Remove GPS Coordinates`** (also available in the Detail toolbar and Map picker).
* **Two-Step Camera Hardware Protection:** If an original file contains native camera hardware EXIF GPS, the application asks for an explicit confirmation to prevent accidental loss of original camera telemetry.
* **Full EXIF & XMP Purge:** Strips all GPS tags and cache references atomically (both in photos and MP4/MOV video XMP), with complete Undo (`Ctrl+Z`) support.

---

### Related Documentation
* [Deep IPTC/XMP Location Mapping & Lightroom Classic Compatibility](/docs/metadata-compatibility-and-file-handling.html#deep-iptcxmp-location-mapping--lightroom-classic-compatibility)
* [Photo Detail Window Overview & Geo Verification](/docs/detail-window-interface-overview.html)
* [Advanced AI Prompting & GPS Variables (`{gps_raw}`, `{loc_hint}`, `{nearby_landmarks}`)](/docs/advanced-ai-prompting-profiles-variables.html)
* [Microstock SEO & Sales Engine (Geo Filter & Green Bubbles)](/docs/microstock-seo-sales-engine.html)

---

### Get Started Now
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
