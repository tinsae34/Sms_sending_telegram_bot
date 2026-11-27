# Delivery Bot

A bilingual (English / አማርኛ) Telegram bot that lets customers in Addis Ababa place package delivery orders through a simple guided chat. Orders are stored in MongoDB, and a loyalty system rewards frequent users with free deliveries.

## Features

- **Guided order flow**: collects pickup, drop-off, phone numbers, location, payer, item description, and quantity step by step
- **Bilingual prompts**: every message is in English and Amharic
- **Input validation**: Ethiopian phone numbers (`09XXXXXXXX` / `+2519XXXXXXXX`) and positive quantities
- **Live location sharing**: uses Telegram's location button and reverse geocodes coordinates to an address with OpenStreetMap Nominatim
- **Smart payer logic**: skips the sender or receiver phone question depending on who pays
- **Loyalty levels**: a level up every 10 deliveries, with one free delivery per level
- **Order history**: `/mydeliveries` shows the last 5 orders
- **Feedback collection**: user feedback saved to MongoDB
- **Persistent state**: Telegram update offset stored in MongoDB, so no messages are reprocessed after a restart
- **Logging**: activity and errors written to `bot_activity.log`
- **SMS helper**: AfroMessage integration for notifying customers (driver-assignment SMS)

##  Bot commands

| Command | Description |
|---|---|
| `/start` | Start a new delivery order |
| `/cancel` | Cancel the current operation |
| `/price` | Show the delivery price list |
| `/level` | Check your level and free-delivery status |
| `/mydeliveries` | View your 5 most recent deliveries |
| `/feedback` | Send feedback |
| `/about` | About the service |
| `/contact` | Contact details |

##  Tech stack

- **Language:** Python 3
- **Database:** MongoDB (PyMongo)
- **APIs:** Telegram Bot API, OpenStreetMap Nominatim, AfroMessage SMS
- **Libraries:** `requests`, `pymongo`, `geopy`, `python-dotenv`

## Getting started

### 1. Clone the repo

```bash
git clone https://github.com/tinsae34/<repo-name>.git
cd <repo-name>
```

### 2. Install dependencies

```bash
pip install requests pymongo geopy python-dotenv
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
BOT_TOKEN=your_telegram_bot_token
MONGO_URI=your_mongodb_connection_string
AFRO_TOKEN=your_afromessage_token
AFRO_SENDER_ID=your_afromessage_sender_id
AT_USERNAME=your_at_username
AT_API_KEY=your_at_api_key
```

Get a bot token from [@BotFather](https://t.me/BotFather) on Telegram.

### 4. Run the bot

```bash
python bot.py
```

##  How it works

1. The user sends `/start` and the bot walks them through each order field.
2. Each answer is validated and saved in a per-user state (`user_states.json`).
3. When the form is complete, the bot assigns an order ID, calculates the user's level, checks free-delivery eligibility, and saves the order to MongoDB.
4. The user can place another order or finish with inline buttons.

## 🗄 Database collections

| Collection | Purpose |
|---|---|
| `deliveries` | Completed delivery orders |
| `feedback` | User feedback |
| `free_delivery` | Tracks used free deliveries per user and level |
| `offset_tracking` | Last processed Telegram update ID |
| `bot_events` | Bot usage events |

##  Security notes

Never commit your `.env` file, logs, or state files. Add this to `.gitignore`:

```
.env
user_states.json
messages.json
bot_activity.log
__pycache__/
```

## Roadmap

- [ ] Automatic driver assignment and SMS notifications
- [ ] Distance-based automatic pricing
- [ ] Admin dashboard for managing orders
- [ ] Order tracking status updates
- [ ] Deploy with Docker

##  Author

**Tinsae**: [GitHub](https://github.com/tinsae34)

##  License

This project is licensed under the MIT License.
