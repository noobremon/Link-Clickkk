# 🎬 Link Clickkk - Universal Social Media Downloader

A powerful, elegant web application for downloading content from multiple social media platforms with just one click. Built with Flask and modern web technologies to provide a seamless downloading experience.

---

## ✨ Key Features

- 🎯 **Auto-Platform Detection** - Automatically identifies the platform from URL
- 🌐 **Multi-Platform Support** - Download from multiple social media platforms
- 📦 **Bulk Downloads** - Process multiple URLs simultaneously
- 🎨 **Beautiful Dark UI** - Modern, responsive interface with smooth animations
- 📂 **File Management** - Browse, view, and manage downloaded content
- 🎬 **High Quality** - Downloads best available quality (video/audio)
- 📝 **Metadata Preservation** - Keeps original titles, descriptions, and timestamps
- ⚡ **Fast & Efficient** - Powered by yt-dlp and instaloader engines
- 💾 **Download History** - Track all your downloads in organized folders
- 🔒 **Privacy Focused** - All downloads stored locally on your machine

---

## 🛠️ Tech Stack

### Backend
- **Flask 2.3.3** - Web framework
- **yt-dlp 2023.10.13** - Universal video downloader
- **instaloader 4.10.1** - Instagram content downloader
- **Requests 2.31.0** - HTTP library
- **Werkzeug 2.3.7** - WSGI utilities

### Frontend
- **HTML5 & CSS3** - Modern, responsive design
- **Vanilla JavaScript** - No framework dependencies
- **Google Fonts (Poppins)** - Typography
- **Custom CSS Animations** - Smooth UI interactions

### Supported Platforms
- YouTube (videos, shorts, playlists)
- Instagram (posts, reels, stories, IGTV)
- TikTok
- Twitter/X
- Facebook
- Reddit
- Twitch
- Vimeo
- Dailymotion
- Pinterest
- LinkedIn
- And more via yt-dlp compatibility

---

## 📁 Project Structure

```
Link Clickkk/
├── app.py                      # Main Flask application & API routes
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
├── downloads/                  # Downloaded content storage (auto-created)
├── static/
│   └── css/                    # Custom stylesheets (empty - using inline CSS)
├── templates/
│   └── index.html             # Main frontend interface (1200+ lines)
└── venv/                       # Virtual environment (not tracked)
```

### 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      USER INTERFACE                          │
│              (index.html - Dark Theme UI)                    │
└────────────────────┬────────────────────────────────────────┘
                     │ AJAX Requests
                     ↓
┌─────────────────────────────────────────────────────────────┐
│                    FLASK APPLICATION                         │
│                       (app.py)                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              API ROUTES                              │   │
│  │  • GET  /                  → Home page               │   │
│  │  • POST /download          → Single download         │   │
│  │  • POST /bulk-download     → Multiple URLs           │   │
│  │  • GET  /downloads         → List files              │   │
│  │  • GET  /download-file     → Serve file              │   │
│  │  • GET  /download-folder   → Serve as ZIP            │   │
│  │  • GET  /supported-platforms → Platform info         │   │
│  │  • POST /clear-downloads   → Clear storage           │   │
│  └─────────────────────────────────────────────────────┘   │
│                           │                                  │
│  ┌────────────────────────┴──────────────────────────┐     │
│  │      UniversalDownloader Class                      │     │
│  │  • detect_platform()                                │     │
│  │  • download_youtube_content()                       │     │
│  │  • download_instagram_content()                     │     │
│  │  • download_tiktok_content()                        │     │
│  │  • download_twitter_content()                       │     │
│  │  • download_facebook_content()                      │     │
│  │  • download_reddit_content()                        │     │
│  │  • download_generic_content()                       │     │
│  └─────────────────────────────────────────────────────┘   │
└────────────────────┬────────────────────────────────────────┘
                     │
         ┌───────────┴──────────┐
         ↓                      ↓
┌──────────────────┐   ┌──────────────────┐
│    yt-dlp        │   │   instaloader    │
│  (Video Engine)  │   │ (Instagram API)  │
└────────┬─────────┘   └────────┬─────────┘
         │                      │
         └──────────┬───────────┘
                    ↓
         ┌─────────────────────┐
         │  Local File System  │
         │  ~/Downloads/       │
         │  SocialMediaDownloads/│
         └─────────────────────┘
```

### 🔑 Key Components

1. **UniversalDownloader Class** - Core downloading logic
   - Platform detection via URL pattern matching
   - Specialized downloaders for each platform
   - Automatic format conversion (MP4)
   - Error handling and validation

2. **Flask Routes** - RESTful API endpoints
   - Single/bulk download handlers
   - File management operations
   - Platform information endpoints

3. **Frontend Interface** - Single-page application
   - Tab-based navigation (Single/Bulk downloads)
   - Real-time status updates
   - Responsive design for all devices
   - Beautiful animations and transitions

---

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- FFmpeg (for video processing)

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/noobremon/Link-Clickkk.git
   cd Link-Clickkk
   ```

2. **Create virtual environment** (Recommended)
   ```bash
   python -m venv venv
   ```

3. **Activate virtual environment**
   - Windows:
     ```bash
     venv\Scripts\activate
     ```
   - macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Install FFmpeg** (Required for video processing)
   - **Windows**: Download from [ffmpeg.org](https://ffmpeg.org/download.html) and add to PATH
   - **macOS**: 
     ```bash
     brew install ffmpeg
     ```
   - **Linux (Ubuntu/Debian)**:
     ```bash
     sudo apt update
     sudo apt install ffmpeg
     ```

---

## ⚙️ Environment Variables

### Optional Configuration

Create a `.env` file in the root directory for custom settings:

```env
# Flask Secret Key (IMPORTANT: Change in production!)
FLASK_SECRET_KEY=your-secret-key-here-change-in-production

# Flask Environment
FLASK_ENV=development

# Download Directory (Optional - defaults to ~/Downloads/SocialMediaDownloads)
DOWNLOAD_DIR=/path/to/custom/download/folder

# Server Configuration
FLASK_HOST=127.0.0.1
FLASK_PORT=5000
```

### Loading Environment Variables

To use environment variables, install `python-dotenv`:
```bash
pip install python-dotenv
```

Then add to `app.py`:
```python
from dotenv import load_dotenv
load_dotenv()
```

**⚠️ Security Note**: Always change the default secret key in production environments!

---

## 🎮 How to Run Locally

### Development Mode

1. **Start the application**
   ```bash
   python app.py
   ```

2. **Access the application**
   - Open your browser and navigate to: `http://localhost:5000`
   - You should see the Link Clickkk interface

3. **Start downloading!**
   - Paste any supported social media URL
   - Click "Download"
   - Watch the magic happen ✨

### Production Mode

For production deployment, use a WSGI server like **Gunicorn**:

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

---

## 🏗️ Build / Deployment Instructions

### Deploy to Heroku

1. **Create Heroku app**
   ```bash
   heroku create your-app-name
   ```

2. **Add buildpacks**
   ```bash
   heroku buildpacks:add --index 1 heroku/python
   heroku buildpacks:add --index 2 https://github.com/jonathanong/heroku-buildpack-ffmpeg-latest.git
   ```

3. **Set environment variables**
   ```bash
   heroku config:set FLASK_SECRET_KEY=your-secret-key
   ```

4. **Create Procfile**
   ```
   web: gunicorn app:app
   ```

5. **Deploy**
   ```bash
   git push heroku main
   ```

### Deploy to Docker

**Dockerfile:**
```dockerfile
FROM python:3.10-slim

# Install FFmpeg
RUN apt-get update && apt-get install -y ffmpeg && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "app:app"]
```

**Build and run:**
```bash
docker build -t link-clickkk .
docker run -d -p 5000:5000 -v ~/Downloads:/app/downloads link-clickkk
```

### Deploy to AWS EC2 / VPS

1. **Connect to your server**
   ```bash
   ssh user@your-server-ip
   ```

2. **Clone and setup**
   ```bash
   git clone https://github.com/noobremon/Link-Clickkk.git
   cd Link-Clickkk
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   sudo apt install ffmpeg
   ```

3. **Setup systemd service**
   Create `/etc/systemd/system/link-clickkk.service`:
   ```ini
   [Unit]
   Description=Link Clickkk Service
   After=network.target

   [Service]
   User=your-user
   WorkingDirectory=/path/to/Link-Clickkk
   Environment="PATH=/path/to/Link-Clickkk/venv/bin"
   ExecStart=/path/to/Link-Clickkk/venv/bin/gunicorn -w 4 -b 0.0.0.0:5000 app:app

   [Install]
   WantedBy=multi-user.target
   ```

4. **Start service**
   ```bash
   sudo systemctl start link-clickkk
   sudo systemctl enable link-clickkk
   ```

5. **Setup Nginx reverse proxy** (Optional but recommended)

---

## 📡 API Endpoints

### 1. `GET /`
- **Description**: Serves the main application interface
- **Response**: HTML page

### 2. `POST /download`
- **Description**: Download content from a single URL
- **Request Body**:
  ```json
  {
    "url": "https://www.youtube.com/watch?v=..."
  }
  ```
- **Response**:
  ```json
  {
    "status": "success",
    "message": "YouTube content downloaded successfully!",
    "title": "Video Title",
    "uploader": "Channel Name",
    "platform": "youtube",
    "type": "video"
  }
  ```

### 3. `POST /bulk-download`
- **Description**: Download from multiple URLs
- **Request Body**:
  ```json
  {
    "urls": [
      "https://www.youtube.com/watch?v=...",
      "https://www.instagram.com/p/...",
      "https://www.tiktok.com/@user/video/..."
    ]
  }
  ```
- **Response**:
  ```json
  {
    "status": "success",
    "message": "Processed 3 URLs",
    "results": [...]
  }
  ```

### 4. `GET /downloads`
- **Description**: List all downloaded files and folders
- **Response**:
  ```json
  {
    "items": [
      {
        "name": "youtube_20240216_123456",
        "type": "folder",
        "file_count": 5
      },
      {
        "name": "video.mp4",
        "type": "file",
        "size": 15728640
      }
    ]
  }
  ```

### 5. `GET /download-file/<filename>`
- **Description**: Download a specific file
- **Response**: File download

### 6. `GET /download-folder/<foldername>`
- **Description**: Download folder as ZIP archive
- **Response**: ZIP file download

### 7. `GET /supported-platforms`
- **Description**: Get list of supported platforms and features
- **Response**: JSON with platform information

### 8. `POST /clear-downloads`
- **Description**: Clear all downloaded files
- **Response**:
  ```json
  {
    "status": "success",
    "message": "Downloads cleared successfully"
  }
  ```

---

## 💡 Usage Examples

### Single Download
1. Navigate to `http://localhost:5000`
2. Stay on the "Single Download" tab
3. Paste URL: `https://www.youtube.com/watch?v=dQw4w9WgXcQ`
4. Click "Download"
5. Wait for success message
6. File saved to: `~/Downloads/SocialMediaDownloads/youtube_YYYYMMDD_HHMMSS/`

### Bulk Download
1. Click on "Bulk Download" tab
2. Paste multiple URLs (one per line):
   ```
   https://www.youtube.com/watch?v=dQw4w9WgXcQ
   https://www.instagram.com/p/ABC123/
   https://www.tiktok.com/@user/video/123456
   ```
3. Click "Download All"
4. Monitor progress for each URL
5. All files organized in separate folders

### Instagram Stories
- Paste profile URL or story URL
- Stories download requires public account
- Example: `https://www.instagram.com/username/`

### YouTube Playlists
- Paste playlist URL
- All videos download automatically
- Example: `https://www.youtube.com/playlist?list=PLxxx`

### Using the API with curl
```bash
# Single download
curl -X POST http://localhost:5000/download \
  -H "Content-Type: application/json" \
  -d '{"url":"https://www.youtube.com/watch?v=dQw4w9WgXcQ"}'

# List downloads
curl http://localhost:5000/downloads

# Get supported platforms
curl http://localhost:5000/supported-platforms
```

### Using the API with Python
```python
import requests

# Download a video
response = requests.post('http://localhost:5000/download', 
    json={'url': 'https://www.youtube.com/watch?v=dQw4w9WgXcQ'})
print(response.json())

# Bulk download
urls = [
    'https://www.youtube.com/watch?v=video1',
    'https://www.instagram.com/p/post1/',
    'https://www.tiktok.com/@user/video/12345'
]
response = requests.post('http://localhost:5000/bulk-download', 
    json={'urls': urls})
print(response.json())
```

---

## 📸 Screenshots

### Main Interface
*(Add screenshot: Main landing page with dark theme)*

### Single Download
*(Add screenshot: Single URL download in action)*

### Bulk Download
*(Add screenshot: Multiple URLs being processed)*

### Download History
*(Add screenshot: File management interface)*

### Supported Platforms
*(Add screenshot: Platform information page)*

---

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

### How to Contribute

1. **Fork the repository**
   ```bash
   git clone https://github.com/noobremon/Link-Clickkk.git
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/YourAmazingFeature
   ```

3. **Make your changes**
   - Write clean, documented code
   - Follow existing code style
   - Test your changes thoroughly

4. **Commit your changes**
   ```bash
   git commit -m "Add: Your amazing feature description"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/YourAmazingFeature
   ```

6. **Open a Pull Request**
   - Describe your changes clearly
   - Reference any related issues
   - Wait for review

### Contribution Guidelines

- ✅ Write clear commit messages
- ✅ Add comments for complex logic
- ✅ Update documentation if needed
- ✅ Test on multiple platforms
- ✅ Follow Python PEP 8 style guide
- ❌ Don't submit untested code
- ❌ Don't include personal/sensitive data

### Report Bugs
Found a bug? [Open an issue](https://github.com/noobremon/Link-Clickkk/issues) with:
- Clear description
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable
- Your environment (OS, Python version)

### Suggest Features
Have an idea? [Open a feature request](https://github.com/noobremon/Link-Clickkk/issues) with:
- Feature description
- Use case explanation
- Mockups/examples (if applicable)

---

## 📄 License

This project is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2026 noobremon

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Third-Party Licenses
- **yt-dlp**: [Unlicense](https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE)
- **instaloader**: [MIT](https://github.com/instaloader/instaloader/blob/master/LICENSE)
- **Flask**: [BSD-3-Clause](https://github.com/pallets/flask/blob/main/LICENSE.rst)

---

## 🚧 Future Improvements

### Planned Features
- [ ] **User Authentication** - Personal accounts with download history
- [ ] **Cloud Storage Integration** - Direct upload to Google Drive, Dropbox
- [ ] **Video Format Options** - Download in MP3, WebM, AVI, etc.
- [ ] **Quality Selector** - Choose from available quality options (480p, 720p, 1080p, 4K)
- [ ] **Scheduled Downloads** - Set downloads for specific times
- [ ] **Browser Extension** - Chrome/Firefox extension for one-click downloads
- [ ] **Mobile App** - Native iOS/Android applications
- [ ] **Queue Management** - Pause, resume, and prioritize downloads
- [ ] **Advanced Filters** - Download only videos matching criteria (duration, size, etc.)
- [ ] **Subtitle Management** - Auto-download and select subtitle languages
- [ ] **Batch URL Import** - Import URLs from CSV/TXT files
- [ ] **Download Speed Limiter** - Bandwidth control
- [ ] **Proxy Support** - Download through proxy servers
- [ ] **Dark/Light Theme Toggle** - User preference settings
- [ ] **Multi-language Support** - Internationalization (i18n)
- [ ] **Progress Notifications** - Desktop/browser notifications
- [ ] **API Rate Limiting** - Prevent abuse and ensure fair usage
- [ ] **Download Analytics** - Statistics and insights dashboard
- [ ] **watermark Removal** (TikTok) - Remove platform watermarks
- [ ] **Auto-Update** - Check for app updates automatically

### Technical Improvements
- [ ] **Database Integration** - PostgreSQL/MongoDB for metadata storage
- [ ] **Redis Caching** - Speed up repeated requests
- [ ] **Celery Task Queue** - Background job processing
- [ ] **WebSocket Support** - Real-time download progress
- [ ] **Docker Compose** - Multi-container orchestration
- [ ] **Unit Tests** - Comprehensive test coverage
- [ ] **CI/CD Pipeline** - Automated testing and deployment
- [ ] **API Documentation** - Swagger/OpenAPI specification
- [ ] **Rate Limiting** - Throttle requests per IP
- [ ] **Logging System** - Structured logging with rotation
- [ ] **Error Tracking** - Sentry or similar integration
- [ ] **Performance Monitoring** - Application metrics

### Platform Additions
- [ ] Spotify (playlist metadata)
- [ ] SoundCloud
- [ ] Telegram
- [ ] WhatsApp Status
- [ ] Tumblr
- [ ] Flickr
- [ ] 9GAG
- [ ] Bandcamp

---

## 🙏 Acknowledgments

- **yt-dlp** - Powerful video downloader
- **instaloader** - Instagram content loader
- **Flask** - Lightweight web framework
- **FFmpeg** - Multimedia processing
- All contributors and users of this project

---

## 📞 Support

- **GitHub Issues**: [Report bugs or request features](https://github.com/noobremon/Link-Clickkk/issues)
- **Discussions**: [Ask questions and share ideas](https://github.com/noobremon/Link-Clickkk/discussions)
- **Email**: support@example.com *(Update with your email)*

---

## ⚖️ Disclaimer

This tool is for **personal and educational use only**. Users are responsible for complying with:
- Platform Terms of Service
- Copyright laws in their jurisdiction
- Content creator rights
- Privacy regulations

**Respect content creators** - Always obtain permission before downloading and redistributing content that isn't yours.

---

<div align="center">

**Made with ❤️ by [noobremon](https://github.com/noobremon)**

⭐ Star this repo if you find it useful!

[Report Bug](https://github.com/noobremon/Link-Clickkk/issues) · [Request Feature](https://github.com/noobremon/Link-Clickkk/issues) · [Contribute](https://github.com/noobremon/Link-Clickkk/pulls)

</div>
