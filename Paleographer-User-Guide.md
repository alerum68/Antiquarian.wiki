# Paleographer (Analyze) User Guide

Paleographer reads historical document images and transcribes handwritten records into structured JSON using configured AI models.

---

## Processing Modes

### 1. Single Sheet / Interactive Mode
Use this when reviewing challenging handwriting or testing prompt accuracy:
1. Select the record type from the dropdown:
   - **Parish**: Baptism, marriage, and burial registers with priest, witness, and godparent roles.
   - **Scrip**: Métis scrip applications, affidavits, powers of attorney, and discharge certificates.
   - **Census**: Population schedules, household groupings, and demographic facts.
2. Select an image file or PDF page.
3. Click **Transcribe Sheet**.
4. The transcription results appear in the review editor. Make any manual corrections in the data table.
5. Click **Save to Master DB**.

### 2. Batch Processing Mode
Use this for full books, microfilm folders, or large document batches:
1. Point Paleographer to a directory containing page images (`.jpg`, `.png`, `.tif`, `.pdf`).
2. Click **Start Batch Analysis**.
3. Paleographer runs each page through the extraction engine in the background and continuously appends verified sheets to `MasterDB_<collection>.json`.

---

## Reviewing Master DB Records

The Master DB editor allows quick verification of extracted fields:
- **Names**: Standardized given names and surnames alongside verbatim extracted spellings.
- **Dates & Places**: Standardized Gregorian dates and historical place descriptions.
- **Roles**: Correct assignment of roles (e.g., Groom, Bride, Father, Mother, Godmother, Witness).
- **Facts**: Specific attributes like age, marital status, occupation, or condition flags.

---

## Customizing Prompts

Record extraction formats are defined in `.pmt` files located in the `Paleographer/prompts/` directory:
- `Parish.pmt`
- `Scrip.pmt`
- `Census.pmt`

Each file contains front-matter schema constraints and prompt instructions. You can edit prompt guidelines to add domain-specific vocabulary or historical terminology relevant to your collection.
