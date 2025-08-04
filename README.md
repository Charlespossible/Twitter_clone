# Twitter Clone Monitor

A production-quality Python application that monitors fraudulent Twitter/X clones and generates weekly reports.

## Features

- Monitors official Twitter handle and any specified fraudulent clones
- Tracks tweets, replies, and mentions in real-time
- Sends immediate notifications via Telegram and/or email when a cloned handle is mentioned
- Generates a weekly PDF report every Sunday at midnight (UTC)
- Stores state in a lightweight SQLite database
- Handles rate limits, errors, and retries gracefully

## Setup Instructions

### 1. Prerequisites

- Python 3.8+
- Twitter Developer Account with API access
- Telegram Bot Token (optional)
- Email account with SMTP access (optional)

### 2. Twitter API Setup

1. Create a Twitter Developer Account at [developer.twitter.com](https://developer.twitter.com/)
2. Create a new app and generate API keys
3. Ensure your app has the following permissions:
   - Read Tweets and user profiles
   - Read and write Direct Messages

### 3. Telegram Bot Setup (Optional)

1. Create a new bot using the [BotFather](https://t.me/BotFather) on Telegram
2. Note down the bot token
3. Get your chat ID by sending a message to [@userinfobot](https://t.me/userinfobot)

### 4. Email Setup (Optional)

1. For Gmail, enable "Less secure app access" or use an App Password
2. For other providers, check their SMTP settings

### 5. Installation

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt