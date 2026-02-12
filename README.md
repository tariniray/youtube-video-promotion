# YouTube Video Promotion Tool

An AI-powered web application that automatically generates YouTube titles, descriptions, tags, and thumbnails from uploaded videos.

## Features

✨ **AI-Powered Content Generation**
- Automatically generates SEO-optimized YouTube titles
- Creates comprehensive video descriptions with keywords
- Generates 15-20 relevant tags for better discoverability
- Creates custom thumbnails with video frame and overlay text

🎨 **Thumbnail Generation**
- Extracts frame from uploaded video
- Adds professional text overlay
- YouTube-standard 1280x720 resolution
- Downloadable PNG format

📋 **Easy to Use**
- Drag and drop video upload
- One-click content generation
- Copy buttons for all content
- Download all content as text file

## How to Use

1. **Open the Application**
   - Open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge)

2. **Upload Your Video**
   - Click on the upload area
   - Select your video file (MP4, MOV, AVI, etc.)
   - Preview your video
   - **Optional:** Enter what your video is about for better content generation

3. **Generate Content**
   - Click "🚀 Generate YouTube Content" button
   - Wait a few seconds for content generation

4. **Review & Download**
   - Review generated title, description, and tags
   - View custom thumbnail with your title overlay
   - Click "Copy" buttons to copy individual sections
   - Click "Download Thumbnail" to save thumbnail image (1280x720 PNG)
   - Click "Download All Content" to save everything as text file

## Technical Details

### AI Integration
- **Smart Content Generation** based on video filename and optional topic input
- **Category Detection** automatically identifies content type (tutorial, gaming, vlog, review, cooking, fitness, tech, music)
- **Context-Aware Titles** generates titles optimized for each category
- **SEO-Optimized Descriptions** with timestamps, bullet points, and calls-to-action
- **Intelligent Tags** based on detected category and topic keywords
- **No API Keys Required** - works completely offline

### Thumbnail Specifications
- **Resolution:** 1280x720 pixels (YouTube standard)
- **Format:** PNG
- **Features:**
  - Video frame background
  - Text overlay with automatic word wrapping
  - Semi-transparent backdrop for readability
  - Decorative corner element

### Browser Requirements
- Modern web browser with JavaScript enabled
- HTML5 video support
- Canvas API support

## File Structure

```
youtube-promo-tool/
├── index.html          # Main application file
└── README.md          # This file
```

## Content Generation Details

### Title Generation
- Maximum 100 characters
- SEO-optimized with relevant keywords
- Attention-grabbing and clickable
- Character count displayed

### Description Generation
- 200-300 words
- Compelling hook at the start
- Clear explanation of video content
- Natural keyword integration
- Call-to-action included
- Professional formatting

### Tag Generation
- 15-20 relevant tags
- Mix of broad and specific keywords
- Niche-specific terms
- Related search terms
- Trending topics when applicable

## Privacy & Data

- All processing happens in your browser
- Videos are not uploaded to external servers
- Only a single frame is sent to Claude API for analysis
- No data is stored permanently

## Troubleshooting

**Video not loading:**
- Ensure your browser supports the video format
- Try converting to MP4 format

**Content not generating:**
- Check your internet connection
- Ensure the video file is not corrupted
- Try with a different video file

**Thumbnail not displaying:**
- Allow the video to load completely first
- Try refreshing the page and uploading again

## Future Enhancements

- [ ] Multiple thumbnail style options
- [ ] Custom thumbnail text editing
- [ ] A/B testing for titles
- [ ] Hashtag suggestions
- [ ] Video chapter/timestamp generation
- [ ] Multi-language support
- [ ] Batch processing for multiple videos

## License

Free to use for personal and commercial projects.

## Support

For issues or suggestions, please provide feedback through the application.

---

**Created with ❤️ for YouTube Content Creators**
