# Quick Fix Guide

## ❌ Error: "spawn ffmpeg ENOENT"

**What it means:** FFmpeg is not installed or not found in your system PATH.

**Quick Fix (2 minutes):**

1. Download FFmpeg: https://www.gyan.dev/ffmpeg/builds/
   - Get: **ffmpeg-release-essentials.zip**

2. Extract to: `C:\ffmpeg`

3. **Choose ONE option:**

   **Option A - Add to PATH (Recommended)**
   - Press `Win + X` → System → Advanced system settings
   - Click "Environment Variables"
   - Edit "Path" under System variables
   - Add new entry: `C:\ffmpeg\bin`
   - Click OK
   - **Restart your terminal/VSCode**

   **Option B - Update .env (Faster)**
   - Open `.env` file
   - Change this line:
     ```
     FFMPEG_PATH=ffmpeg
     ```
   - To this:
     ```
     FFMPEG_PATH=C:\ffmpeg\bin\ffmpeg.exe
     ```

4. Test:
   ```bash
   ffmpeg -version
   ```

5. Run your app again:
   ```bash
   npm start
   ```

✅ **Done!** The error should be fixed.

---

## ⚡ Error: "No YouTube API key configured"

**What it means:** Optional - metadata won't be fetched, but downloads still work.

**Quick Fix (1 minute):**

1. Open `.env` file
2. Add your YouTube API key:
   ```
   YOUTUBE_API_KEY=your-key-here
   ```
3. Get key from: https://console.cloud.google.com/apis/credentials

---

## ⚠️ Warning: "Failed to load proxy list"

**What it means:** Optional - you're not using proxies (which is fine for testing).

**To fix (if needed):**

Create `proxies.txt` in root:
```
http://proxy1.example.com:8080
http://proxy2.example.com:8080
```

---

## ⚠️ Warning: "Cookie file not available"

**What it means:** Optional - can't access age-restricted videos.

**To fix (if needed):**

1. Install browser extension: "Get cookies.txt LOCALLY"
2. Export YouTube cookies
3. Save as `youtube_cookies.txt` in root

---

## 📚 Detailed Guides

- **FFmpeg Installation:** [INSTALL_FFMPEG.md](./INSTALL_FFMPEG.md)
- **Full Setup Guide:** [SETUP_GUIDE.md](./SETUP_GUIDE.md)
- **Environment Config:** [.env.example](./.env.example)

## ✅ What Works Without Optional Config?

- ✅ Video download
- ✅ Audio extraction (needs FFmpeg)
- ✅ Transcription (needs Gemini API key)
- ✅ Content repurposing
- ❌ Video metadata (needs YouTube API key)
- ⚠️ May hit rate limits (consider proxies)
