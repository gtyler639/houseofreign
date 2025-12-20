# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

House of Reign is a phone-based subscription notification system for a fashion brand's upcoming product drop. The application consists of:
- **Frontend**: Serverless vanilla HTML/CSS/JS countdown landing page with phone number subscription form
- **Telegram Integration**: Frontend sends phone numbers directly to Telegram bot for admin notifications
- **Backend** (optional/legacy): Express.js API server with SQLite database and Twilio SMS integration

## Development Commands

### Local Development
```bash
# Install dependencies
npm install

# Run in development mode (with auto-reload)
npm run dev

# Run in production mode
npm start
```

### Database
- SQLite database file: `subscribers.db` (auto-created on first run)
- No migration commands needed - schema is created automatically on server start

### Testing
No automated tests are currently configured. Manual testing workflow:
1. Start server: `npm run dev`
2. Open `http://localhost:3000` in browser
3. Test subscription with email and/or phone
4. Check server logs for SMS sending confirmation
5. Verify health endpoint: `curl http://localhost:3000/api/health`

## Environment Setup

Copy `env.example` to `.env` and configure:
```bash
cp env.example .env
```

**Required variables:**
- `PORT` - Server port (default: 3000)
- `NODE_ENV` - Environment (production/development)
- `FRONTEND_URL` - CORS origin URL
- `TWILIO_ACCOUNT_SID` - Twilio account identifier
- `TWILIO_AUTH_TOKEN` - Twilio authentication token
- `TWILIO_FROM_NUMBER` - Twilio phone number for SMS (E.164 format: +1234567890)
- `TELEGRAM_BOT_TOKEN` - Telegram bot token from BotFather
- `TELEGRAM_CHAT_ID` - Your Telegram chat ID to receive notifications

**Optional:**
- `TWILIO_MESSAGING_SERVICE_SID` - Use Messaging Service instead of individual number
- `DB_PATH` - Custom database path (default: ./subscribers.db)

## Architecture

### Request Flow (Serverless)
1. User submits phone number → `script.js` validates (10 digits required)
2. Frontend sends POST directly to Telegram Bot API with phone number
3. Telegram delivers message to configured chat ID
4. Success response → UI shows confirmation message

**Note**: Bot token and chat ID are hardcoded in `script.js` for serverless deployment. This is intentionally public for this use case.

### Database Schema
```sql
subscribers (
  id INTEGER PRIMARY KEY,
  email TEXT,
  phone TEXT,              -- Original format entered by user
  phone_e164 TEXT,         -- E.164 normalized format for Twilio
  opted_out BOOLEAN,       -- SMS opt-out status
  created_at DATETIME,
  is_active BOOLEAN,       -- Email unsubscribe status
  UNIQUE(email, phone)
)
```

### Phone Number Handling
- Frontend accepts digits only (10-digit US numbers)
- Backend normalizes to E.164 format using `libphonenumber-js`
- Twilio requires E.164 format (+1XXXXXXXXXX)
- Both formats stored for reference

### SMS Opt-in/Opt-out Flow
- Twilio webhook endpoint: `/api/sms/inbound` (must be configured in Twilio console)
- STOP keywords: STOP, STOP ALL, UNSUBSCRIBE, CANCEL, END, QUIT
- Resubscribe: START
- Help: HELP
- Updates `opted_out` flag in database

### Security Features
- Helmet.js security headers
- CORS restricted to `FRONTEND_URL`
- Rate limiting: 100 requests per 15 minutes per IP on `/api/*` routes
- Input validation using `validator` library
- Phone validation using `libphonenumber-js`
- 10MB request body limit

## Key Files

- `server.js` - Express backend with API endpoints, database logic, and Telegram notification function
- `index.html` - Landing page with countdown timer and phone subscription form
- `script.js` - Frontend classes: CountdownTimer, SubscriptionForm (phone-only), SmoothAnimations
- `styles.css` - Custom styling (not analyzed in detail)

## API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/health` | GET | Health check (status, timestamp, uptime) |
| `/api/subscribe` | POST | Create subscriber (phone number required) |
| `/api/subscribers/count` | GET | Get active subscriber count |
| `/api/unsubscribe` | POST | Deactivate email subscription (legacy) |
| `/api/sms/inbound` | POST | Twilio webhook for SMS replies (STOP/START/HELP) |
| `/api/sms/status` | POST | Twilio delivery status callback (logs only) |

## Deployment

See `DEPLOYMENT.md` for complete DigitalOcean VPS deployment instructions including:
- Nginx reverse proxy configuration
- PM2 process management
- SSL with Let's Encrypt
- Automated database backups

**Twilio Configuration Required:**
1. Set inbound SMS webhook URL in Twilio console → `https://yourdomain.com/api/sms/inbound`
2. (Optional) Set status callback URL → `https://yourdomain.com/api/sms/status`

## Common Patterns

### Adding New Subscriber Fields
1. Update table schema in `server.js:56-67`
2. Add validation function if needed (see `validateEmail`, `validatePhone`)
3. Update INSERT statement in `server.js:159-169`
4. Add form field to `index.html`
5. Update `script.js` SubscriptionForm class to capture new field

### Modifying SMS Messages
- Confirmation message: `server.js:178` (opt-in confirmation)
- STOP reply: `server.js:293` (opt-out confirmation)
- HELP reply: `server.js:298` (help text)
- START reply: `server.js:313` (resubscribe confirmation)

### Telegram Configuration (Serverless)
- Bot token and chat ID hardcoded in `script.js:140-141`
- Message format in `script.js:142`
- Sends directly to Telegram API from browser
- To update credentials: modify `botToken` and `chatId` constants in `submitToAPI()` method

### Countdown Timer Target
- Hardcoded in `script.js:231`: `const targetISO = '2026-01-20T00:00:00-05:00'`
- Change date for new product drops
