# Troubleshooting & FAQ

## Common Issues & Solutions

### 1. TamperMonkey script is not capturing records
- **Cause**: Browser permissions or script matching rules are outdated.
- **Fix**: Check that `Voyageur.js` is enabled in TamperMonkey. Ensure you are on the supported record view URL on Ancestry or FamilySearch.

### 2. Paleographer reports "API Rate Limit Exceeded" (HTTP 429)
- **Cause**: Exceeded provider request quota or tokens-per-minute limits.
- **Fix**: Paleographer automatically retries with exponential backoff. For large batch runs, reduce batch concurrency or verify tier quota in your provider account dashboard.

### 3. Database locked error in Registrar / Gazetteer
- **Cause**: RootsMagic is currently running and holding an exclusive SQLite file lock.
- **Fix**: Close RootsMagic completely. Check Task Manager to ensure no background `RootsMagic.exe` process remains active.

### 4. Image download incomplete or corrupt
- **Cause**: Network interruption during LAC/Canadiana microfilm download.
- **Fix**: Re-run the gather command for the same reel or volume. Voyageur checks existing files on disk and resumes downloading only missing or zero-byte images.
