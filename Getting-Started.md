# Getting Started with Antiquarian

## System Requirements

- **Operating System**: Windows 10 or Windows 11 (64-bit).
- **Python**: Python 3.12 or newer.
- **Browser**: Google Chrome, Microsoft Edge, or Mozilla Firefox with the TamperMonkey extension (required for Ancestry and FamilySearch gathers).
- **AI Access**: A Google Gemini API key.

---

## Installation Steps

1. **Clone or Download the Repository**:
   ```bash
   git clone https://github.com/alerum68/Antiquarian.git
   cd Antiquarian
   ```

2. **Set Up a Virtual Environment**:
   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Install the TamperMonkey Browser Script**:
   - Open TamperMonkey in your browser.
   - Create a new userscript and paste the contents of `Voyageur/Voyageur.js`.
   - Save and enable the script. It automatically detects Ancestry and FamilySearch record pages.

5. **Launch the Application**:
   ```bash
   python Antiquarian.py
   ```

---

## First-Run Setup

When Antiquarian opens, navigate to the **Global Settings** tab:
1. Enter your Google Gemini API key.
2. Configure your working directories:
   - **Root Project Directory**: Where your project data and master databases live.
   - **Raw Downloads Directory**: Where Voyageur places downloaded images.
   - **Output Directory**: Where Archivist exports GEDCOM files.
3. Click **Save Settings**.
