# Voyageur (Gather) User Guide

Voyageur handles automated retrieval of archival images and index data from online repositories.

---

## Supported Repositories

### 1. Library and Archives Canada (LAC) & Canadiana
- **Microfilm Reels & Volume Assets**: Direct programmatic downloading without requiring browser automation.
- **Usage**:
  1. Select the **LAC** tab in Voyageur.
  2. Enter the Heritage Canadiana reel number (e.g., `C-12345`) or LAC volume ID.
  3. Specify page ranges if downloading a portion of a volume.
  4. Click **Start Download**. Images download with multi-threaded workers and automatically populate a scaffold Master DB JSON.

### 2. FamilySearch Church Registers
- **Image Index & Citation Retrieval**:
  1. Open the target church register film page on FamilySearch in your browser.
  2. The `Voyageur.js` TamperMonkey script will display a floating gather control.
  3. Click **Extract Index Data**. Voyageur captures the Image Index table, transcriptions, and citation metadata.
  4. Duplicate entries referencing overlapping film segments are linked automatically.

### 3. Ancestry Census Records
- **Scraped Transcriptions & Image Retrieval**:
  1. Navigate to the desired census page on Ancestry with TamperMonkey active.
  2. Click **Capture Record**. The script extracts all household rows and initiates image download into your configured downloads staging folder.

---

## Tips for Stable Downloads

- **Rate Limits**: If downloading large microfilm rolls (1,000+ pages), keep download concurrency at 2-3 workers to avoid temporary HTTP 429 throttling from archival servers.
- **Interrupted Downloads**: Voyageur maintains a `.checkpoint` JSON file in the target folder. If interrupted, restarting the gather resumes from the last completed page without refetching existing images.
