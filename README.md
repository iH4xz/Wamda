# Wamda
Wamda is a Closed Source Telegram Bot for downloading content and be used in private chats and groups.

# ⚡ Wamda Bot (ومضة) — Premium Telegram Media Downloader & AI Servant

Wamda Bot is a high-performance, multi-featured Telegram bot designed to provide instant media downloads, premium group management, and a highly interactive, sass-infused AI comedy servant experience. Built for reliability, scale, and premium aesthetics, Wamda Bot serves thousands of daily users and groups.

> [!IMPORTANT]
> **Proprietary & Closed-Source Software**
> This repository contains proprietary code and documentation for the Wamda Bot system. The code, designs, and assets are closed-source and protected under intellectual property laws. Redistribution, public cloning, modification, or unauthorized deployment of this software is strictly prohibited.
> 
> * **Online Bot**: Access and use the online bot at [t.me/WamdaBot](https://t.me/WamdaBot)
> * **More Info**: Read more details on the project homepage at [ih4xz.pro/projects/wamda](https://ih4xz.pro/projects/wamda/)

---

## 🚀 Core Features

Wamda Bot offers an extensive suite of features categorized into media downloading, AI chat interactions, and administrative management.

### 1. 📥 Universal Media Downloader
Wamda is equipped with a powerful asynchronous download engine that handles direct and streaming media:
*   **Social Platforms**: Instant downloading from TikTok, YouTube (videos, playlists, audio extraction), and Spotify (tracks, albums, playlists).
*   **Universal Downloader**: Gold and VIP users can download *any* content type from *any* valid URL. Supported formats include PDFs, documents (Word, Excel, PowerPoint), audio, videos, images, archives (ZIP, RAR, 7z), and application packages (APKs).
*   **Trigger Keywords**: Downloads are initiated automatically when a message contains a URL and specific triggers (e.g., `تحميل`, `تنزيل`, `حفظ`, `صوت`, `pdf`).

### 2. 🎭 Comedy AI Servant Chat
Engage with a personalized AI servant character built directly into the bot:
*   **Personality**: Sassy, funny, and "respectfully rude" digital servant character with a touch of Arabic/Saudi dialect humor.
*   **Triggers**: Responds to servant keywords like `خادم`, `خادمي`, mentions (e.g. `@bot_username`), or direct replies to the bot's messages.
*   **AI Backend**: Configured to run on Google's Gemini API (Gemini 1.5 Pro/Flash) or self-hosted LLMs (e.g., Qwen 2.5, Llama 3.1) via Ollama or llama.cpp for cost-efficient local inference.

### 3. 👥 Dual-Verification Group Integration
Optimized for group chats, Wamda provides seamless integration with a two-tier safety limit system:
*   **Dual Limits**: For a download to proceed in a group, *both* the user's personal quota and the group's quota must have remaining capacity.
*   **Group Controls**: Admins can toggle settings like automatic message deletion, requester mentions, processing indicator animations, and captions.

### 4. 💎 Plan-Based Access Tiers
Access features and daily limits are partitioned into four subscription plans:
*   🆓 **Free Plan**: 10 downloads/day. Basic video and audio downloads.
*   👑 **Premium Plan**: 50 downloads/day. Adds Spotify downloads, YouTube playlists, HD splitting, and advanced file splitting.
*   💎 **Gold Plan**: 100 downloads/day. Adds priority processing queues and Universal Downloader access.
*   🔥 **VIP Plan**: Unlimited downloads (999,999 limit). Unlimited file splitting, priority queues, and full access.

### 5. 🔌 WordPress & API Client Sync
Wamda connects directly to a remote WordPress site and a custom WordPress integration plugin to allow:
*   Real-time user activation sync.
*   Remote license/code validation.
*   Synchronized user stats and plans between the website database and Telegram.

### 6. 📊 Admin Panels & Live Monitoring
Administrators have access to robust management utilities:
*   **Interactive Panel**: `/mgtusers` and `/settings` commands spawn intuitive inline-keyboard dashboards to change plans, block users, or modify group limits in real-time.
*   **Status Monitoring**: Administrative commands print active download tasks, system resources, memory details, and network load graphs.

---

## 🛠️ Tech Stack & Architecture

Wamda Bot is engineered in Python with an asynchronous architecture built for speed and durability.

*   **Runtime**: Python 3.10+
*   **Framework**: `python-telegram-bot` (v20+)
*   **Download Utilities**: `yt-dlp` & `spotdl`
*   **Database**: PostgreSQL / SQLite (via dynamic database adapters)
*   **AI Engine**: Google Gemini API / Ollama / llama.cpp
*   **Web Integration**: FastAPI & WordPress API Client

For licensing queries or further information regarding deployment, contact the project owner.

---

## 📞 Support & Inquiries

*   **Official Homepage**: [ih4xz.pro/projects/wamda](https://ih4xz.pro/projects/wamda/)
*   **Telegram Support / Owner**: [@iH4xz](https://t.me/iH4xz)
*   **Active Telegram Bot**: [@WamdaBot](https://t.me/WamdaBot)
