AI Agent Assistant

A production-ready Telegram bot built with Python 3.11 and aiogram 3.x that allows developers to connect multiple LLM providers and deploy custom workflow plugins instantly.

Features
- Connect multiple LLM providers easily
- Support custom workflow plugins
- Deploy to Telegram instantly
- Async SQLite persistence for user configurations

Local Setup
1. Clone the repository.
2. Create a virtual environment: python3 -m venv venv
3. Activate virtual environment: source venv/bin/activate
4. Install dependencies: pip install -r requirements.txt
5. Copy .env.example to .env and fill in your BOT_TOKEN.
6. Run the bot: python main.py

Cloud Deployment
This bot is fully compatible with free cloud platforms like Render and Koyeb.
- Create a new Web Service or Background Worker.
- Connect your repository.
- Set build command: pip install -r requirements.txt
- Set start command: python main.py
- Add environment variable BOT_TOKEN with your Telegram bot token.
