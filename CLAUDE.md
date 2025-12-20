# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

House of Reign is a subscription-based notification system for a fashion brand's upcoming product drop. The application consists of:
- **Frontend**: Vanilla HTML/CSS/JS countdown landing page with email/SMS subscription form
- **Backend**: Express.js API server with SQLite database
- **SMS Integration**: Twilio for SMS notifications and opt-in/opt-out management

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

**Optional:**
- `TWILIO_MESSAGING_SERVICE_SID` - Use Messaging Service instead of individual number
- `DB_PATH` - Custom database path (default: ./subscribers.db)

## Architecture

### Request Flow
1. User submits form (email and/or phone) → `script.js` handles validation
2. POST to `/api/subscribe` → `server.js` validates and stores in SQLite
3. If phone provided → Twilio SMS confirmation sent with opt-out instructions
4. Success response → UI shows confirmation message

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

- `server.js` - Express backend with all API endpoints and database logic
- `index.html` - Landing page with countdown timer and subscription form
- `script.js` - Frontend classes: CountdownTimer, SubscriptionForm, SmoothAnimations
- `styles.css` - Custom styling (not analyzed in detail)

## API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/health` | GET | Health check (status, timestamp, uptime) |
| `/api/subscribe` | POST | Create subscriber (email and/or phone required) |
| `/api/subscribers/count` | GET | Get active subscriber count |
| `/api/unsubscribe` | POST | Deactivate email subscription |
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

### Countdown Timer Target
- Hardcoded in `script.js:231`: `const targetISO = '2025-12-04T00:00:00-05:00'`
- Change date for new product drops
