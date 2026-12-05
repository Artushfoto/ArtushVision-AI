---
title: "Microstock Distribution and Smart FTP Uploader"
description: "Streamline your microstock workflow with the Smart FTP Uploader. Features per-server multi-threading, automated CSV generation, and visual status tracking."
---

# Global Microstock Distribution and Smart FTP Uploader

[← Back to ArtushVision AI Home](https://vision.artushfoto.eu)

**Distribute your portfolio to dozens of stock agencies in just a few clicks. ArtushVision AI eliminates manual work with intelligent tracking, auto-reconnects, and dynamic CSV generation.**

Uploading photos and videos to multiple stock agencies can be a full-time job. Dropped connections, strict rate limits, and the difficulty of tracking what was uploaded where can ruin a professional workflow. The ArtushVision AI FTP Uploader handles the heavy lifting in the background, allowing you to focus on your creative work.


## Per-Server Multi-Threading and Auto-Retry

Not all stock agencies are built the same. While some servers can handle aggressive uploads, others, such as Zoonar or Freepik, may temporarily block users for opening too many connections at once.

* **Custom Thread Control:** Assign a specific number of concurrent upload threads (1 to 10) to each individual FTP server to stay within agency limits.
* **Smart Fallback:** If the application detects a "421 Too many connections" error, it automatically drops the thread count and seamlessly reconnects without failing the batch.
* **Auto-Resumes and Retries:** Set global retry limits for dropped connections or server timeouts to ensure your files always reach their destination.

**Global Distribution & Smart FTP Suite**

<a href="/docs/images/ftp-multiple-upload.webp" target="_blank" class="screenshot-link">
  <img src="/docs/images/ftp-multiple-upload.webp" alt="ArtushVision AI - Multi-threaded FTP Uploader for Microstock Distribution" width="100%" class="screenshot-img" loading="lazy">
</a>   
<div style="height: 15px;"></div>

### Automated FTP Distribution and Smart Grid Status Tracking

<video src="video/ftp-upload.mp4" width="100%" autoplay loop muted playsinline title="ArtushVision AI - Smart FTP Upload and Status Tracking">
  ArtushVision AI - Multi-threaded FTP uploading, custom agency server groups configuration, and automated status tracking badges in the main photo grid.
</video>
<p><a href="video/ftp-upload.mp4" target="_blank" style="font-size: 0.9em;">Watch tutorial: How to use FTP upload and status tracking workflow (full size)</a></p>

---

## Dynamic CSV Generation and Category Mapping

Skip the manual spreadsheet work. The FTP module is deeply integrated with a powerful [Category Matrix](/docs/category-matrix.html) that translates your internal organization into agency-specific requirements.

* **Automated CSV Upload:** Assign a specific CSV template to an FTP server. When you start an upload, the application automatically generates the required CSV file with correct agency category IDs and uploads it alongside your media.
* **Temporary File Cleanup:** Generated CSV files are automatically removed from your local drive once the upload is complete to maintain a clean workspace. (You can edit these templates in the [CSV Editor](/docs/settings-configuration-customization.html#advanced-csv-template-editor)).
* **Agency Profiles:** Group your servers into Profiles (e.g., Exclusive Video Agencies or Main Stock Photo) to select multiple targets with a single click.
* **Built-in Agency Presets & Templates:** Includes ready-to-use FTP presets and CSV templates for major stock agencies—including **Adobe Stock, Shutterstock, Alamy, Canva, 123RF, Magnific/Freepik, Motion Elements, Pond5, Depositphotos, Dreamstime, and Envato**.
* **Save Assignments Without Uploading:** Use the **Save** button directly inside the FTP dialog to persist your CSV template assignments and server settings without starting an immediate upload.
* **Alamy Browser Automation:** Pair your Alamy CSV exports with our **[Alamy Supertagger & CSV Autofill](/docs/alamy-supertagger.html)** Chrome extension to autofill titles, descriptions, keywords, categories, and Top 10 Supertags directly inside Alamy Image Manager.

---

<h2 id="agency-profiles-and-server-groups">Agency FTP Profiles and Upload Server Groups</h2>
Speed up your distribution workflow by grouping multiple stock agencies together for simultaneous batch uploads.

Click to `File` → `Settings` → `Manage FTP Servers` or Select files and Click On Bottom Bar → `Upload via FTP` → `Manage FTP Servers`


<a href="/docs/images/ftp-server-index.webp" target="_blank" class="screenshot-link" style="max-width: 800px; margin: 20px 0;">
  <img src="/docs/images/ftp-server-index.webp" alt="ArtushVision AI - Manage Microstock FTP Agencies and Servers" style="width: 800px;" class="screenshot-img" loading="lazy">
</a>
<div style="height: 15px;"></div>

Click to `Add FTP` or `Double click` to FTP Agency → `Add or Update FTP Settings`

<a href="/docs/images/ftp-editor.webp" target="_blank" class="screenshot-link" style="max-width: 600px; margin: 20px 0;">
  <img src="/docs/images/ftp-editor.webp" alt="ArtushVision AI - FTP Upload Settings and Server Editor" style="width: 400px;" class="screenshot-img" loading="lazy">
</a>
<div style="height: 15px;"></div>

* **Custom Server Groups:** Create user-defined profiles (e.g., "Video Agencies" or "Editorial Only") to save your current selection of target FTP servers.
* **One-Click Distribution:** Select your pre-saved profile from the dropdown menu to instantly target all servers belonging to that specific group.
* **Independent Configuration:** Profile settings are safely stored independently of the main application, ensuring stability and allowing for easy backups.

Select `FTP Agencies` and `Save Profile Group`

<a href="/docs/images/ftp-group-profiles.webp" target="_blank" class="screenshot-link" style="margin: 0; max-width: 800px; flex: 1 1 auto;">
    <img src="/docs/images/ftp-group-profiles.webp" alt="ArtushVision AI - Microstock FTP Custom Server Groups Configuration" style="width: 100%; max-width: 800px;" class="screenshot-img" loading="lazy">
  </a>
<div style="height: 15px;"></div>

---

## Advanced Tracking and Visual Status Badges

Go to `Upload via FTP` → `Upload Status`

Never upload the same file twice by accident. ArtushVision AI remembers the complete upload history of every asset directly within the file metadata.

* **Micro-Badges in Grid:** Instantly see tiny agency badges (e.g., S for Shutterstock, A for Adobe, F for Freepik) directly on your photo thumbnails in the main grid. These badges appear automatically after a successful FTP upload, but you can also add them manually. You can simply type the name of any agency to track it, even if you don't have an FTP connection configured for it.
* **Persistent Metadata XMP Stamping:** Whether generated automatically or entered manually, the upload history is permanently written into the file's XMP/IPTC metadata. This ensures your tracking upload history is preserved forever, even if you move your files to another drive or open them in another software.
* **Safeguard Logic:** A built-in protection system automatically skips files that have already been successfully uploaded to the target agency in the past.

**FTP history badge in Main Grid**

<a href="/docs/images/ftp-badge.webp" target="_blank" class="screenshot-link" style="margin: 0; max-width: 400px; flex: 1 1 auto;">
    <img src="/docs/images/ftp-badge.webp" alt="ArtushVision AI - FTP Upload History Badges in Photo Grid" style="width: 100%; max-width: 400px;" class="screenshot-img" loading="lazy">
  </a>
<div style="height: 15px;"></div>

**FTP upload history editor**

Right-Mouse-click to any image in main grid → `Edit FTP History (Selection)`

<a href="/docs/images/ftp-badge-editor.webp" target="_blank" class="screenshot-link" style="margin: 0; max-width: 100%; flex: 1 1 auto;">
    <img src="/docs/images/ftp-badge-editor.webp" alt="ArtushVision AI - Edit Microstock FTP Upload History" style="width: 100%; max-width: 100%;" class="screenshot-img" loading="lazy">
  </a>
<div style="height: 15px;"></div>

**Add FTP history badge**

Setup upload history → `Select or add servers, where is file already uploaded`

<a href="/docs/images/ftp-add-badge.webp" target="_blank" class="screenshot-link" style="margin: 0; max-width: 400px; flex: 1 1 auto;">
    <img src="/docs/images/ftp-add-badge.webp" alt="ArtushVision AI - Manually Add FTP Status Badge to File Metadata" style="width: 100%; max-width: 400px;" class="screenshot-img" loading="lazy">
  </a>
<div style="height: 15px;"></div>

---

## Three-State Workflow Filtering

Manage thousands of assets with surgical precision using the dedicated FTP filters in the top bar.

* **Uploaded State:** View only assets that have successfully reached a specific agency.
* **Not Uploaded State:** Isolate files that still need to be distributed.
* **Ignore State:** Mark specific files to be skipped for certain agencies without removing them from your project.

**Advanced FTP filter**

Go to `Filter Toolbar` → `Advanced FTP Filter`

<a href="/docs/images/ftp-filter.webp" target="_blank" class="screenshot-link" style="margin: 0; max-width: 500px; flex: 1 1 auto;">
    <img src="/docs/images/ftp-filter.webp" alt="ArtushVision AI - Advanced FTP Upload Filter for Microstock Assets" style="width: 100%; max-width: 500px;" class="screenshot-img" loading="lazy">
  </a>
<div style="height: 15px;"></div>

---

## Smart FTP Pre-Check & Alphabetical Sorting Guard
To protect contributors from costly metadata rejections and search ranking penalties, ArtushVision AI now introduces an automated **FTP Pre-Check Engine** that validates all queued files before uploading:
* **Instant Verification on Upload:** The moment you click `Upload via FTP`, the pre-check engine analyzes all selected assets in milliseconds before any server connection is initiated.
* **Alphabetical Order Detection (A–Z Spam Warning):**  
  Stock agency search algorithms frequently demote or flag assets whose keywords are sorted strictly alphabetically (A–Z), treating it as automated spam or lazy keywording. If a photo contains 4 or more alphabetically ordered keywords, ArtushVision AI displays a clear warning and recommends running **Strategic SEO Sort (`Ctrl+Shift+S`)** first.
* **Min/Max Limits Enforcement:** Validates your Title character length, Description length, and Keyword counts against your configured grid rules, instantly flagging any files that violate minimum or maximum agency requirements.
* **Non-Destructive & Safe:** The pre-check never modifies your files automatically. It presents an actionable summary list of flagged files, allowing you to cancel and fix issues with one click or proceed intentionally.

  <a href="images/ftp-guard.webp" target="_blank" class="screenshot-link">
  <img src="images/ftp-guard.webp" alt="ArtushVision AI Smart FTP Pre-Check & Alphabetical Sorting Guard" width="100%" class="screenshot-img" loading="lazy">
</a>
<div style="height: 15px;"></div>

---

## Smart FTP Upload Tracking & Distribution Manager

Go to `Upload via FTP` → `Upload Status`

Managing submissions across multiple stock agencies often leads to confusion about which file has already been sent where. The new **FTP Upload Tracking** provides complete visibility and full control over your entire distribution workflow:

* **Instant Submission Overview:** View the exact upload status for every file across all connected agencies at a single glance.
* **Automatic Gap Detection:** The system compares your files with your configured FTP profiles and immediately highlights missing destinations where files have yet to be submitted.
* **Flexible Target Selection:** Simply tick the checkboxes next to any pending agencies you wish to target, without having to reconfigure FTP endpoints manually.
* **Duplicate Prevention:** Avoid accidental double uploads, saving bandwidth, time, and potential agency rejections.
* **Streamlined Batch Queueing:** Send remaining files to multiple unsubmitted agencies in one smooth, automated run.

  <a href="images/ftp-tracking-manager.webp" target="_blank" class="screenshot-link">
  <img src="images/ftp-tracking-manager.webp" alt="ArtushVision AI Smart FTP Upload Tracking & Distribution Manager" width="100%" class="screenshot-img" loading="lazy">
</a>
<div style="height: 15px;"></div>

---

### Professional Workflow in 3 Steps:

1. **Filter and Select:** Use the grid filters to show only Not Uploaded files and select the batch you want to distribute.
2. **Choose Profile:** Open the FTP Uploader, pick a pre-saved Agency Profile, and hit Upload.
3. **Monitor and Stamp:** The application manages queues, threads, and auto-generated CSVs in the background, instantly stamping your thumbnails with success badges.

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
