# 🎬 Elite Video Downloader

A full-stack web app that fetches video metadata and streams downloads in multiple qualities. Built with a **FastAPI** backend powered by **yt-dlp** and **FFmpeg**, and a clean HTML/JS frontend.

> ⚠️ **Disclaimer:** This project is for educational and personal use. Only download content you own or have permission to use, and respect each platform's Terms of Service and copyright laws.

## ✨ Features

- 🔍 Fetch video title, thumbnail, duration and all available formats from a URL
- 🎞️ Three download modes: **Video + Audio**, **Video-only**, **Audio-only** (MP3/M4A)
- 🧩 Automatic **FFmpeg merging** of separate video/audio streams into a single `.mp4`
- 📦 Chunked proxy streaming — downloads trigger a save dialog instead of opening a tab
- 🌍 Multi-platform URL detection: YouTube, Instagram, TikTok, Facebook
- 🆓 100% free — no login required

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, FastAPI, Uvicorn |
| Extraction | yt-dlp |
| Media processing | FFmpeg (via `imageio-ffmpeg`) |
| HTTP streaming | httpx |
| Deployment | Render (`render.yaml`) |

## 🚀 Getting Started

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the backend

```bash
uvicorn main:app --reload --port 8000
```

### 3. Open the frontend

Open `index.html` in your browser (or serve it statically). API docs are available at `http://localhost:8000/docs`.

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/fetch` | Extract video metadata and available formats |
| `GET` | `/api/download` | Proxy-stream a media file as a download |
| `GET` | `/api/merge-download` | Merge video + audio streams via FFmpeg and stream the result |

## ☁️ Deployment

The repo includes a `render.yaml` blueprint for one-click deployment on [Render](https://render.com).

## 🔒 Security Notes

- **Never commit `cookies.txt` or any session/credential files.** They are gitignored — keep them local or use your host's secret-file feature.
- If cookies are ever exposed, invalidate the sessions immediately (sign out of all sessions / change your password).

## 📬 Author

**Sonu Kumar** — [Portfolio](https://sonustm896810-beep.github.io/portfolio/) · [Fiverr](https://www.fiverr.com/sonu_896) · [GitHub](https://github.com/sonustm896810-beep)
