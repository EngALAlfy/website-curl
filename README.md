# 📸 ScreenCrawl - Website Screenshot & Video Crawler

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A powerful web-based tool that crawls websites and captures full-page screenshots or scroll videos of every internal page. Perfect for visual documentation, archival, testing, and auditing.

![Node.js](https://img.shields.io/badge/Node.js-18+-green?logo=node.js)
![Puppeteer](https://img.shields.io/badge/Puppeteer-21+-blue?logo=puppeteer)
![License](https://img.shields.io/badge/License-MIT-yellow)

## ✨ Features

- 🔗 **Automatic Link Discovery** - Crawls all internal links on your website
- 📸 **Full-Page Screenshots** - Captures entire pages with scroll support for lazy-loaded content
- 🎬 **Video Recording** - Records smooth scrolling videos of any webpage _(NEW!)_
- 🎨 **Beautiful Web UI** - Modern glassmorphism design with Tailwind CSS
- ⚡ **Real-time Progress** - Live updates via Socket.io
- 📱 **Responsive Viewports** - Desktop, laptop, tablet, and mobile options
- 📁 **Session History** - Browse and manage previous crawl sessions
- 🧠 **Smart URL Deduplication** - Detects similar URL patterns to avoid duplicate content
- ⚙️ **Configurable Settings** - Max pages, scroll delay, timeouts, and more
- 💾 **Download Media** - Save screenshots as ZIP or download videos directly

## 🚀 Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- npm (comes with Node.js)
- [FFmpeg](https://ffmpeg.org/download.html) (required for video recording feature)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/ialalfy/website-curl.git
   cd website-curl
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the server**

   ```bash
   npm start
   ```

4. **Open your browser**
   ```
   http://localhost:3000
   ```

## 🎯 Usage

1. Enter the **website URL** you want to crawl (e.g., `https://example.com`)
2. Configure your settings:
   - **Max Pages**: Maximum number of pages to capture (1-100)
   - **Viewport**: Screen width for screenshots (Desktop, Laptop, Tablet, Mobile)
   - **Scroll Delay**: Time between scroll steps for lazy-loading content
   - **Timeout**: Maximum wait time per page
   - **Wait After Load**: Extra time to wait after page load
3. Click **Start Crawling**
4. Watch the real-time progress and screenshot gallery
5. Click any screenshot to view full-size or download

## ⚙️ Configuration Options

### Screenshot Mode

| Option          | Default | Description                               |
| --------------- | ------- | ----------------------------------------- |
| Max Pages       | 20      | Maximum number of pages to crawl          |
| Viewport Width  | 1920px  | Screenshot width (Desktop)                |
| Scroll Delay    | 100ms   | Delay between scroll steps                |
| Page Timeout    | 30s     | Maximum time to wait for page load        |
| Wait After Load | 1000ms  | Additional wait time after page is loaded |
| Smart Dedup     | On      | Skip URLs with similar patterns           |

### Video Recording Mode

| Option          | Default | Description                                    |
| --------------- | ------- | ---------------------------------------------- |
| Scroll Speed    | 50px    | Pixels per frame (lower = slower/smoother)     |
| Frame Rate      | 30 FPS  | Video frame rate (15, 24, 30, or 60)           |
| Pause at Top    | 1000ms  | Duration to pause at top before scrolling      |
| Pause at Bottom | 1000ms  | Duration to pause at bottom after scrolling    |
| Viewport Width  | 1920px  | Video width (Desktop)                          |
| Page Timeout    | 30s     | Maximum time to wait for page load             |
| Wait After Load | 2000ms  | Wait time for dynamic content before recording |

## 📁 Project Structure

```
website-curl/
├── server.js           # Express server with Puppeteer crawler
├── package.json        # Dependencies and scripts
├── public/
│   ├── index.html      # Web UI with Tailwind CSS
│   └── app.js          # Frontend JavaScript
├── screenshots/        # Generated screenshots (auto-created)
├── videos/             # Generated videos (auto-created)
└── README.md
```

## 🛠️ Tech Stack

- **Backend**: Node.js, Express.js
- **Browser Automation**: Puppeteer
- **Real-time Communication**: Socket.io
- **Frontend**: HTML5, Tailwind CSS v3, Vanilla JavaScript
- **Styling**: Glassmorphism, Animated Gradients, Dark Theme

## 🔧 API Endpoints

| Method | Endpoint            | Description                          |
| ------ | ------------------- | ------------------------------------ |
| GET    | `/api/sessions`     | List all previous crawl sessions     |
| GET    | `/api/sessions/:id` | Get details of a specific session    |
| DELETE | `/api/sessions/:id` | Delete a session and its screenshots |

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Islam H Alalfy**

- Website: [alalfy.com](https://alalfy.com)
- GitHub: [@ialalfy](https://github.com/engalalfy)

---

<p align="center">
  Made with ❤️ by <a href="https://alalfy.com">Islam H Alalfy</a>
</p>
