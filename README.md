# 📰 AI News Summarizer (n8n Workflow)

An automation project built with [n8n](https://n8n.io/) that fetches tech news from Hacker News, summarizes and translates it into Arabic using Google Gemini AI, and sends it as a single message to Telegram every morning.

## 🚀 How it works
1. **Schedule Trigger**: Runs every day at 8:00 AM.
2. **RSS Read**: Fetches the latest articles from Hacker News.
3. **Limit**: Selects only the top 5 articles.
4. **Basic LLM Chain + Gemini**: Summarizes each article in two lines in Arabic.
5. **Aggregate**: Combines the 5 summaries into a single message.
6. **Telegram**: Sends the final daily digest to your Telegram chat.

## 🛠️ How to use
1. Download the `Ai news summarizer (1).json` file from this repository.
2. Open n8n, and click on `Import from file` (or drag and drop the JSON file into the canvas).
3. Add your own API credentials (Google Gemini API Key, and Telegram Bot Token) to the respective nodes.
4. Activate the Workflow!

