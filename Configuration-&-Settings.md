# Configuration & Settings

Scriptorium persists settings in a `.env` file located in the application root directory. You can edit these settings through the **Global Settings** tab in the desktop application or by editing `.env` directly.

---

## Environment Variables Reference

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `OPENAI_API_KEY` | OpenAI API key for transcription passes | `sk-...` |
| `ANTHROPIC_API_KEY` | Anthropic API key (optional alternative) | `sk-ant-...` |
| `GEMINI_API_KEY` | Google Gemini API key (optional alternative) | `AIza...` |
| `LLM_PROVIDER` | Active AI provider (`openai`, `anthropic`, `gemini`, `local`) | `openai` |
| `LLM_MODEL` | Specific model identifier | `gpt-4o`, `claude-3-5-sonnet-latest` |
| `LOCAL_LLM_BASE_URL` | Base URL if using a local OpenAI-compatible endpoint | `http://localhost:11434/v1` |
| `PROJECT_DIR` | Main directory for active project files | `C:\Genealogy\Projects` |
| `DOWNLOADS_DIR` | Staging folder for downloaded raw image files | `C:\Genealogy\Downloads` |
| `OUTPUT_DIR` | Target folder for exported GEDCOM files | `C:\Genealogy\Exports` |
| `ROOTSMAGIC_DB` | Default path to your `.rmtree` database | `C:\Genealogy\FamilyTree.rmtree` |
| `NEWBERRY_DIR` | Path to extracted Newberry Historical County Boundaries shapefiles | `C:\Genealogy\Newberry` |

---

## Directory Organization

A standard project folder structure looks like:
```text
C:\Genealogy\Projects\Assumption_Parish_1850\
├── images\
│   ├── page_001.jpg
│   └── page_002.jpg
├── MasterDB_Assumption_Parish_1850.json
└── Assumption_Parish_1850.ged
```

- **`images/`**: Contains raw scans or photos.
- **`MasterDB_*.json`**: The structured intermediate database produced by Voyageur or Paleographer.
- **`*.ged`**: The final genealogical tree file exported by Archivist.
