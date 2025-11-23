# Setup Guide - Simple Content AI

## Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables

Create a `.env` file in the root directory:

```env
# Required - Replace with your actual keys
GEMINI_API_KEY=<your-gemini-api-key>

# Optional but recommended
YOUTUBE_API_KEY=<your-youtube-api-key>
FFMPEG_PATH=/usr/bin/ffmpeg
NODE_ENV=development

# Optional
HF_API_KEY=<your-huggingface-api-key>
HEADLESS=true
```

### 3. Optional: Configure Proxies (Recommended for YouTube)

Create a `proxies.txt` file in the root directory:

```
http://username:password@proxy1.example.com:8080
http://username:password@proxy2.example.com:8080
http://proxy3.example.com:3128
```

**Note:** One proxy per line. Replace username:password with your actual credentials. You can use authenticated or non-authenticated proxies.

### 4. Optional: Add YouTube Cookies (For age-restricted content)

1. Install a browser extension like "Get cookies.txt LOCALLY"
2. Go to YouTube.com and make sure you're logged in
3. Export cookies to a file
4. Save the file as `youtube_cookies.txt` in the root directory

### 5. Run the Application

**CLI Mode:**
```bash
npm start
```

**With command-line arguments:**
```bash
node script.js "https://www.youtube.com/watch?v=VIDEO_ID"
```

**API Server Mode:**
```bash
npm run api
```

## Addressing Common Warnings

### ⚡️ "No YouTube API key configured"
- **Impact**: Metadata (title, description, views, likes) won't be fetched
- **Still works**: Video download and transcription will work fine
- **Fix**: Add `YOUTUBE_API_KEY` to your `.env` file
- **Get key**: https://console.cloud.google.com/apis/credentials

### ⚠️ "Failed to load proxy list"
- **Impact**: All requests go through your IP (may hit rate limits)
- **Still works**: Yes, proxies are optional
- **Fix**: Create `proxies.txt` file with proxy list
- **Alternative**: Leave as-is if you don't need proxies

### ⚠️ "Cookie file not available"
- **Impact**: Can't access age-restricted or login-required content
- **Still works**: Yes, for public videos
- **Fix**: Export YouTube cookies to `youtube_cookies.txt`
- **When needed**: Only for restricted content

### ℹ️ "proxy": null
- **Impact**: No proxy rotation (uses your IP)
- **Still works**: Yes
- **Fix**: Add proxies to `proxies.txt`
- **When needed**: For high-volume scraping or to avoid rate limits

## Environment Validation

The application now validates required environment variables at startup:

✅ **Required:**
- `GEMINI_API_KEY` - Used for content generation and transcription

⚠️ **Optional but recommended:**
- `YOUTUBE_API_KEY` - For metadata fetching
- `FFMPEG_PATH` - For audio/video processing
- `NODE_ENV` - For environment-specific behavior

## Health Check

When running the API server, check health status:

```bash
curl http://localhost:3000/health
```

Response:
```json
{
  "status": "ok",
  "timestamp": "2025-11-23T..."
}
```

## Troubleshooting

### Issue: "Missing required environment variables"
**Solution:** Create `.env` file with `GEMINI_API_KEY`

### Issue: "Failed to download video"
**Solutions:**
1. Add proxies to `proxies.txt`
2. Add YouTube cookies to `youtube_cookies.txt`
3. Check if the video is available in your region

### Issue: "Command 'ffmpeg' not found" or "spawn ffmpeg ENOENT"
**Solution:** 
- **Windows**: See [INSTALL_FFMPEG.md](./INSTALL_FFMPEG.md) for detailed instructions
- **Linux**: `sudo apt-get install ffmpeg`
- **Mac**: `brew install ffmpeg`
- Or download from https://ffmpeg.org/
- After installation, set `FFMPEG_PATH` in `.env` or add to system PATH

### Issue: Transcription fails
**Solution:** Ensure `GEMINI_API_KEY` is valid and has API quota

## Docker Setup

If using Docker, mount the following files:

```bash
docker run -d \
  --env-file .env \
  -v $(pwd)/youtube_cookies.txt:/etc/secrets/youtube_cookies.txt \
  -v $(pwd)/proxies.txt:/app/proxies.txt \
  -p 3000:3000 \
  simple-content-ai
```

## API Endpoints

### POST /api/v1/content
Repurpose content from a URL

**Request:**
```json
{
  "url": "https://www.youtube.com/watch?v=VIDEO_ID",
  "platform": "youtube",
  "contentType": "video",
  "options": {
    "limit": 1
  }
}
```

### GET /api/v1/content/regenerate
Regenerate content for specific platform

**Request:**
```json
{
  "text": "Your content here...",
  "options": {
    "platforms": ["twitter"],
    "customPrompt": "Make it more engaging"
  }
}
```

### GET /health
Health check endpoint

## Best Practices

1. **Use proxies** for production to avoid rate limits
2. **Add YouTube cookies** if you need to access restricted content
3. **Set up YouTube API key** for complete metadata
4. **Use environment-specific `.env` files** (`.env.development`, `.env.production`)
5. **Monitor API quotas** for Gemini API
6. **Rotate proxies regularly** to avoid bans

## What Works Without Optional Configuration?

✅ **Without YouTube API Key:**
- Video download ✓
- Audio extraction ✓
- Transcription ✓
- Content repurposing ✓
- Missing: Video metadata (title, views, likes)

✅ **Without Proxies:**
- All features work ✓
- Risk: May hit rate limits with heavy usage

✅ **Without Cookies:**
- Public videos work ✓
- Missing: Age-restricted or login-required content

## Support

For issues or questions, refer to:
- Main README.md
- REFACTORING_SUMMARY.md
- Check logs for detailed error messages
