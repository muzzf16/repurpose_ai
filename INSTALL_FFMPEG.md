# Installing FFmpeg on Windows

FFmpeg is required for audio/video processing. Here's how to install it:

## Method 1: Download and Install (Recommended)

### Step 1: Download FFmpeg

1. Go to: https://www.gyan.dev/ffmpeg/builds/
2. Download: **ffmpeg-release-essentials.zip** (smaller, ~70MB)
   - Or: **ffmpeg-release-full.zip** (complete, ~150MB)

### Step 2: Extract

1. Extract the ZIP file to a permanent location, for example:
   ```
   C:\ffmpeg
   ```
2. You should have this structure:
   ```
   C:\ffmpeg\
   ├── bin\
   │   ├── ffmpeg.exe
   │   ├── ffplay.exe
   │   └── ffprobe.exe
   ├── doc\
   └── presets\
   ```

### Step 3: Add to PATH

**Option A - Add to System PATH (Recommended)**

1. Press `Win + X` and select "System"
2. Click "Advanced system settings" on the right
3. Click "Environment Variables"
4. Under "System variables", find and select "Path"
5. Click "Edit"
6. Click "New"
7. Add: `C:\ffmpeg\bin`
8. Click "OK" on all dialogs
9. **Restart your terminal/IDE** for changes to take effect

**Option B - Just update .env file**

If you don't want to modify PATH, just update your `.env` file:

```env
# Point directly to ffmpeg.exe
FFMPEG_PATH=C:\ffmpeg\bin\ffmpeg.exe
```

### Step 4: Verify Installation

Open a **new** terminal/PowerShell and run:

```bash
ffmpeg -version
```

You should see FFmpeg version information.

## Method 2: Using Chocolatey (If you have it)

```bash
choco install ffmpeg
```

## Method 3: Using Scoop (If you have it)

```bash
scoop install ffmpeg
```

## Method 4: Using Winget (Windows 11+)

```bash
winget install Gyan.FFmpeg
```

## Troubleshooting

### Error: "ffmpeg is not recognized..."

**Solution:** 
1. Make sure you added `C:\ffmpeg\bin` to PATH (not just `C:\ffmpeg`)
2. **Restart your terminal/VSCode** after adding to PATH
3. Or set `FFMPEG_PATH=C:\ffmpeg\bin\ffmpeg.exe` in `.env`

### Error: "spawn ffmpeg ENOENT"

This is the error you're currently seeing. Solutions:

1. **Quick Fix:** Update `.env`:
   ```env
   FFMPEG_PATH=C:\ffmpeg\bin\ffmpeg.exe
   ```

2. **Permanent Fix:** Add `C:\ffmpeg\bin` to system PATH and restart terminal

### Verify it's working

After installation, run this test:

```bash
# Should show version info
ffmpeg -version

# Or test with Node.js
node -e "const { spawn } = require('child_process'); const p = spawn('ffmpeg', ['-version']); p.stdout.on('data', d => console.log(d.toString()));"
```

## Quick Test After Installation

Once FFmpeg is installed, restart your terminal and run:

```bash
npm start
```

The "spawn ffmpeg ENOENT" error should be gone!

## What FFmpeg Does in This App

- Extracts audio from downloaded videos
- Converts audio to WAV format (required for transcription)
- Processes audio with specific settings (16kHz, mono, PCM)

Without FFmpeg, the app can't process videos for transcription.
