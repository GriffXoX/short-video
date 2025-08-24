# 🎬 Short Video Automation System

A local automation system that generates and posts 6 faceless 60-second videos daily to YouTube Shorts, TikTok, Instagram Reels, and X (Twitter). Uses NVIDIA GPU acceleration and runs entirely on local machine with free-tier tools.

## 🎯 Features

- **AI-Powered Content Generation**: Local LLM generates video prompts and ideas
- **Faceless Video Creation**: Text-to-image + image-to-video pipeline
- **Multi-Platform Publishing**: Automated posting to 4 major platforms
- **Playlist Management**: Organizes videos into thematic series
- **GPU Acceleration**: NVIDIA-optimized rendering and generation
- **Modular Architecture**: Plugin-based extensible design

## 🛠️ Core Modules

1. **Prompt Generator** (`src/prompt_generator/`)
   - Local LLM integration (Falcon via LM Studio)
   - AI-generated video ideas and scripts

2. **Video Composer** (`src/video_composer/`)
   - Stable Diffusion for image generation
   - Kling/Deforum for image-to-video conversion
   - 60-second faceless video creation

3. **Audio Layer** (`src/audio/`)
   - ElevenLabs or free TTS alternatives
   - Background music integration
   - Audio synchronization

4. **Playlist Manager** (`src/playlist_manager/`)
   - Video tagging and categorization
   - Series organization
   - Metadata management

5. **Platform Poster** (`src/platform_poster/`)
   - YouTube Shorts API integration
   - TikTok, Instagram, X automation
   - Headless browser automation (Puppeteer/Selenium)

6. **Scheduler** (`src/scheduler/`)
   - Daily 6-video generation pipeline
   - Queue management
   - Error handling and retry logic

## 🚀 Quick Start

### Prerequisites

- Python 3.9+
- Node.js 18+
- NVIDIA GPU with CUDA support
- Docker (optional for containerization)

### Installation

```bash
# Install Python dependencies
pip install -r requirements.txt

# Install Node.js dependencies
npm install

# Setup environment variables
cp .env.example .env
# Edit .env with your API keys and configuration
```

### Configuration

1. Configure LM Studio with Falcon model
2. Setup Stable Diffusion with NVIDIA optimization
3. Add platform API credentials to `.env`
4. Customize prompt templates in `config/prompts.json`

### Running the System

```bash
# Generate and post videos
python main.py

# Run scheduler for daily automation
python src/scheduler/main.py

# Docker deployment
docker-compose up -d
```

## 📁 Project Structure

```
short-video/
├── src/
│   ├── prompt_generator/
│   ├── video_composer/
│   ├── audio/
│   ├── playlist_manager/
│   ├── platform_poster/
│   └── scheduler/
├── config/
├── data/
├── output/
├── tests/
├── docker/
└── docs/
```

## 🔧 Tech Stack

- **Backend**: Python (FastAPI), Node.js
- **AI/ML**: Stable Diffusion, Local LLMs, Transformers
- **Video**: FFmpeg, OpenCV, MoviePy
- **Automation**: Selenium, Puppeteer
- **Storage**: JSON, SQLite
- **Deployment**: Docker, Docker Compose

## 📝 MVP Goals

- [x] Generate 1 faceless video from LLM prompt
- [x] Save metadata in local JSON
- [x] Render video with captions and music
- [x] Post to YouTube Shorts via API

## 🎮 GPU Optimization

- CUDA-accelerated Stable Diffusion
- Optimized Deforum settings for 60s clips
- GPU-based video rendering and encoding

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details
