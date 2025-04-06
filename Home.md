# 📚 YT-Downloader 

## 🌟 Overview
**A comprehensive guide to using and developing the YT-Downloader application**

## 📑 Table of Contents
- [User Guide](#-user-guide)
- [Developer Documentation](#-developer-documentation)
- [API Reference](#-api-reference)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [Screenshots](#-application-screenshots)

## 📖 User Guide
### 🖥️ Basic Usage
1. Paste YouTube URL in input field
2. Click "Analyze Video"
3. Select format/quality
4. Monitor download progress
5. Access history from sidebar

### 🎚️ Advanced Features
- Theme customization
- Download presets
- Network monitoring
- Batch downloading

## 👩💻 Developer Documentation
### 🛠️ Setup Guide
```bash
git clone https://github.com/Mrtracker-new/YT-Downloader.git
cd YT-Downloader
pip install -r requirements.txt
```

### 🧩 Architecture
```mermaid
flowchart TD
    A[User Interface] --> B[Flask Server]
    B --> C[yt-dlp Library]
    C --> D[FFmpeg Processing]
    D --> E[Download Manager]
    E --> F[File Storage]
```

## 🔌 API Reference
### Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/analyze` | Process video URL |
| `GET` | `/download/<id>` | Initiate download |
| `GET` | `/progress` | Get download stats |

## 🚨 Troubleshooting
**Common Issues**
- 🔍 FFmpeg not found
- 🌐 Network errors
- ⏳ Download timeouts
- 🎞️ Preview generation failures

## 👥 Contributing
**Workflow**
1. Fork repository
2. Create feature branch
3. Commit changes
4. Open PR
5. Code review
6. Merge approval

## 🖼️ Application Screenshots

<div align="center" style="display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; padding: 20px;">
  <figure>
    <img src="screenshots/1.png" alt="Main Interface">
    <figcaption>📺 Main Application Interface</figcaption>
  </figure>
  <figure>
    <img src="screenshots/2.png" alt="Video Analysis">
    <figcaption>🔍 Video Analysis Process</figcaption>
  </figure>
  <figure>
    <img src="screenshots/3.png" alt="Preview Feature">
    <figcaption>🎥 Video Preview Functionality</figcaption>
  </figure>
  <figure>
    <img src="screenshots/4.png" alt="Format Selection">
    <figcaption>📋 Format Selection Dialog</figcaption>
  </figure>
  <figure>
    <img src="screenshots/5.png" alt="Audio Options">
    <figcaption>🎧 Audio Quality Settings</figcaption>
  </figure>
  <figure>
    <img src="screenshots/6.png" alt="Progress Tracking">
    <figcaption>⏳ Download Progress Monitoring</figcaption>
  </figure>
  <figure>
    <img src="screenshots/7.png" alt="Completion Alert">
    <figcaption>✅ Download Completion Notification</figcaption>
  </figure>
  <figure>
    <img src="screenshots/8.png" alt="Dark Theme">
    <figcaption>🌑 Dark Mode Interface</figcaption>
  </figure>
  <figure>
    <img src="screenshots/9.png" alt="Download History">
    <figcaption>📜 Download History Panel</figcaption>
  </figure>
  <figure>
    <img src="screenshots/10.png" alt="Light Theme">
    <figcaption>🌞 Light Mode Interface</figcaption>
  </figure>
</div>