# ProResume Bot Wiki

Welcome to the ProResume Bot wiki! This documentation will help you understand, set up, and use the ProResume Telegram Bot.

## 📚 Table of Contents

1. [Getting Started](#getting-started)
2. [Features](#features)
3. [Development Guide](#development-guide)
4. [API Reference](#api-reference)
5. [FAQ](#faq)

## Getting Started

### Prerequisites
- Cloudflare Workers account
- Telegram Bot Token
- Node.js (v14+)
- Git

### Quick Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/ProResumeTelegramBot.git
   cd ProResumeTelegramBot
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables:
   Create a `.env` file with:
   ```env
   BOT_TOKEN=your_telegram_bot_token
   WORKER_URL=your_worker_url
   CHANNEL_ID=your_telegram_channel_id
   ```

## Features

### Resume Builder
- Multiple templates
- Custom sections
- PDF export
- Real-time preview

### Portfolio Generator
- Professional templates
- File attachments
- Custom domains
- Social media integration

### Admin Panel
- User management
- Template management
- Analytics dashboard
- Broadcast messages

## Development Guide

### Project Structure
