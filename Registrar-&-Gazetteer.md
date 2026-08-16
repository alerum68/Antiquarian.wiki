# Registrar & Gazetteer Maintenance Tools

The Registrar and Gazetteer tools perform automated database cleanup and geographical standardization directly on RootsMagic database files (`.rmtree`).

---

## Safety Precaution: Database Backup

> **CRITICAL**: Both tools modify database records directly.
> 1. **Close RootsMagic completely** before running Registrar or Gazetteer.
> 2. **Make a backup copy** of your `.rmtree` file before proceeding.

---

## Registrar: Duplicate Person Detection

Registrar scans your database for individuals who may have been entered multiple times under slight name variations, alternate spellings, or estimated birth dates.

### Using Registrar:
1. Select the **Registrar** tab in Antiquarian.
2. Point to your `.rmtree` file.
3. Configure matching thresholds:
   - **Name Match Sensitivity**: Strict, Moderate, or Fuzzy (Metaphone / Levenshtein).
   - **Birth Year Tolerance**: Acceptable date variance (e.g., ±2 years).
   - **Parent Matching**: Check whether parents' names must match to trigger a duplicate flag.
4. Click **Scan for Duplicates**.
5. Registrar creates RootsMagic **To-Do / Task** entries for each candidate duplicate pair, allowing you to review and merge them inside RootsMagic.

---

## Gazetteer: Historical County Boundary Normalization

Modern county names often do not match the historical jurisdictions that existed when an event took place. Gazetteer adjusts place names in your tree to reflect historical boundaries at the exact date of the event.

### Using Gazetteer:
1. Ensure the Newberry Atlas of Historical County Boundaries shapefile dataset is downloaded and extracted in your configured Newberry directory.
2. Select your `.rmtree` file in the **Gazetteer** tab.
3. Click **Analyze Places**.
4. Gazetteer compares each event date and coordinate/place against the historical boundary database.
5. Click **Apply Standardized Names** to update place records.
