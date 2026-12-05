---
title: "GPS Geotagging: Assign Coordinates Manually or from GPX Track"
description: "Learn how to geotag photos in ArtushVision AI. Easily assign precise GPS coordinates manually or sync location data automatically from GPX track logs."
---

# Simple Geotagging Photos: Manual Coordinates and GPX Track Import

[← Back to ArtushVision AI Home](https://vision.artushfoto.eu)

## 📍 Interactive GPS Assignment & Instant Geo-Verification

A comprehensive GPS assignment and editing workflow has been added directly to the Photo Detail window:

* **Where and How to Add GPS:**  
  When an image lacks camera GPS metadata, an **`📍 Add GPS`** button appears in the bottom toolbar of the Detail window (or **`✏ Edit GPS`** for manually assigned coordinates). Clicking it launches an interactive map dialog where you can locate the spot using instant search, by clicking anywhere on the map, dragging the marker pin, or manually entering precise latitude and longitude coordinates. You can toggle between **Google Maps (Hybrid, Satellite, Roadmap)** and **OpenStreetMap** layers, and click the **`👁️ Street View`** button to open a full 360° panorama in your browser for immediate visual confirmation of the location before saving.

* **Dialog Geometry Memory:**  
  The GPS Picker window automatically remembers its screen position and dimensions across sessions, launching at your preferred size and layout every time.

* **Why Add GPS (Geo Filter & SEO Relevance):**  
  Adding GPS coordinates provides much more than just standard EXIF/XMP metadata—it supplies concrete **Geographical Evidence** for the ArtushVision AI decision pipeline. The moment location is confirmed, a photo geo-context is built immediately, running all existing keywords through the **Geo Filter**:
  
  1. Names of countries, cities, states, regions, and prominent landmarks/POIs matching the coordinates are instantly verified as **geo-confirmed (green bubbles)**.
  
  2. Confirmed location terms receive maximum weight in SEO and KWQ scoring and are safeguarded against accidental removal or demotion during keyword sorting.
  
  3. This dramatically improves photo discoverability and relevance on stock agency search engines without requiring a camera with built-in GPS hardware.

Right mouse click - `Assign GPS coordinates`

  <a href="images/gps-manual-asignment.webp" target="_blank" class="screenshot-link">
  <img src="images/gps-manual-asignment.webp" alt="ArtushVision AI Interactive GPS Assignment" width="100%" class="screenshot-img" loading="lazy">
</a>
<div style="height: 15px;"></div>

---

## Camera Clock Drift Calculator & Reference Photo Sync
Eliminate the headache of synchronizing out-of-sync camera clocks with GPX tracks:
* **Reference Photo Method (Artush GPX Tracker):**  
  Simply take a single photo of your smartphone screen displaying your GPS tracking app (such as the free companion [Artush GPX Tracker](https://gpxtracker.artushfoto.eu)). In the GPS dialog, open the **Time Offset Calculator**, type in the time visible on the photo's screen, and the engine automatically computes the exact second-accurate clock drift.
* **Sub-Second Accuracy:** Photos are matched to your GPX route with sub-second precision, accounting for local daylight saving time and camera drift.

---

## GPS Removal & Privacy Anonymization
For sensitive commercial shoots, private residential locations, or protected wildlife habitats, you can now strip GPS coordinates cleanly:
* **1-Click Location Removal:** Right-click any photo or multi-photo selection in the grid and choose **`Remove GPS Coordinates`** (also available in the Detail toolbar and Map picker).
* **Two-Step Camera Hardware Protection:** If an original photo contains native camera hardware EXIF GPS, the application requests an explicit confirmation to prevent accidental loss of original camera telemetry.
* **Full EXIF & XMP Purge:** Strips all GPS tags and cache references atomically, with complete Undo (`Ctrl+Z`) support.

---

### Automatic GPX Track Geotagging & Time Synchronization

You can now reconstruct the exact geographical positions of entire photo sessions directly from GPS track recordings logged by outdoor GPS devices, fitness trackers, smartwatches, or smartphone hiking apps:

* **Unified GPX Mode in GPS Picker:**  
  Inside the GPS Picker dialog, simply switch the mode toggle from **`📍 Manual GPS`** to **`📈 GPX Track`**. Clicking **`Select GPX file...`** loads standard GPX tracks (v1.0 & v1.1) with elevation and UTC timestamps, rendering the entire route polyline directly onto the interactive map.

* **High-Precision Time-Matching Algorithm:**  
  Photos are matched to the track by synchronizing image capture timestamps with recorded trackpoints using an ultra-fast binary search (`bisect`) engine with sub-second linear position and elevation interpolation.

* **Camera Clock Drift & Time Zone Correction:**  
  Cameras often have clocks set incorrectly or set to local daylight saving time without embedded UTC offsets. The GPX panel includes:
  * **Camera Time Zone Selector:** Full timezone offset range from `UTC-12:00` to `UTC+14:00` with automatic detection of your system timezone.
  * **Clock Drift Fine-Tuning:** Numerical drift entry in seconds (`+/-` seconds) to compensate for camera clocks that were slightly ahead or behind real GPS time.

* **Smart Gap Protection (No False Positions):**  
  To prevent assigning erroneous interpolated positions across pauses in tracking (e.g., flights, tunnels, indoor breaks, or vehicle drives), the engine enforces strict limits:
  * **Max Time Gap:** Adjustable threshold (e.g., 5 min) beyond which timestamps are rejected rather than blindly interpolated.
  * **Max Distance Jump:** Filters out GPS telemetry anomalies and sudden teleportation artifacts.
  * **Quality Categorization:** Matches are classified into **MATCHED** (reliable), **UNCERTAIN** (borderline), and **UNMATCHED**. An optional checkbox allows you to selectively include or exclude uncertain points.

* **Visual Map Inspection of Photo Locations:**  
  Before committing any metadata to your files, all matched photos appear as interactive marker pins along the GPX polyline on Leaflet/Google Maps. Clicking any pin zooms in and displays the filename, timestamp offset, and matching status in a real-time tooltip.

  <a href="images/time-sync-in-artushvision-ai.webp" target="_blank" class="screenshot-link">
  <img src="images/time-sync-in-artushvision-ai.webp" alt="ArtushVision AI Camera Clock Drift Calculator & Reference Photo Sync" width="100%" class="screenshot-img" loading="lazy">
</a>
<div style="height: 15px;"></div>

---

### Batch GPS Assignment & Strict Protection Lock

Geotagging multiple photos in bulk is now fast, secure, and non-destructive:

* **Grid Context Menu & Batch Bar Integration:**  
  Select any number of photos in the main grid and right-click to choose **`📍 Assign GPS coordinates to selection...`** (or use the batch edit toolbar). The action is available for both single and multi-photo selections.

* **Strict GPS Protection Lock (Zero Data Overwrites):**  
  To protect valuable camera originals, bulk operations enforce a strict, two-tier protection lock:
  * **Camera EXIF GPS Protected:** Any photo with existing GPS coordinates (whether from camera EXIF, manual placement, or previous GPX runs) is **strictly locked and skipped**.
  * **Explicitly Cleared State Respected:** If coordinates were previously removed by the user, bulk operations respect this choice and will not re-tag the file.
  * The dialog banner clearly displays: **`Selected`**, **`Eligible (no GPS)`**, and **`Protected (already has GPS)`** counts.

* **Efficient Single-Call Reverse Geocoding:**  
  When applying GPS coordinates to dozens or hundreds of images simultaneously, the application performs a smart, single reverse geocoding lookup (or spatial ~1km clustering for GPX tracks). It automatically populates missing **Country** and **City** fields without redundant network calls, while strictly preserving any existing user metadata.

* **Full Undo / Redo (`Ctrl+Z` / `Ctrl+Y`):**  
  Both single and bulk GPS operations (manual coordinate assignment, GPX geotagging, or coordinate removal) are fully integrated into the global Undo history stack. If you accidentally apply coordinates to the wrong folder selection, pressing **`Ctrl+Z`** immediately restores all original metadata, caches, and SEO scores atomically.

---

### [Deep IPTC/XMP Location Mapping & Lightroom Classic Compatibility](https://vision.artushfoto.eu/docs/metadata-compatibility-and-file-handling.html#deep-iptcxmp-location-mapping--lightroom-classic-compatibility)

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
