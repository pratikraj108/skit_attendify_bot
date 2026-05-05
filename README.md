# Attendify Bot

A Telegram bot for analyzing student attendance data.

## Features

- 📋 Parse ERP data
- 📊 Upload and analyze Excel files
- 📄 Process CSV files
- 📈 Generate attendance statistics and graphs

## Setup

### Prerequisites

- Python 3.8+
- pip
- Virtual environment (recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/skit_attendify_bot.git
   cd skit_attendify_bot
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   ```bash
   # Copy the example file
   cp .env.example .env
   
   # Edit .env and add your Telegram bot token
   # Get your token from BotFather on Telegram
   ```

5. **Run the bot**
   ```bash
   python bot.py
   ```

## Configuration

Create a `.env` file in the root directory with the following variables:

```env
TELEGRAM_BOT_TOKEN=your_bot_token_here
```

**Never commit the `.env` file to git.** Use `.env.example` as a template for other developers.

## Project Structure

- `bot.py` - Main bot application and handlers
- `logic.py` - Business logic for attendance calculations
- `parser.py` - Data parsing utilities
- `graph.py` - Graph generation functions

## Security Notes

- Bot tokens and API keys are stored in `.env` and excluded from git via `.gitignore`
- Always use environment variables for sensitive data
- Don't commit `.env` file to version control

## License

MIT License
