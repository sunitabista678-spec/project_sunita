# Uthopia Parking 🚗

A car parking management system built with Next.js, ready to deploy on Vercel.

## Features
- Real-time parking lot grid with colour-coded spots
- Vehicle check-in and check-out with digital tickets
- Automatic fee calculation by vehicle type
- Receipt generation
- Revenue tracking and transaction history
- Configurable rates and lot settings

## Deploy to Vercel (Step-by-Step)

### Option A — Deploy via GitHub (Recommended)

1. Create a free account at [github.com](https://github.com)
2. Create a new repository called `uthopia-parking`
3. Upload all these project files to the repository
4. Go to [vercel.com](https://vercel.com) and sign up with your GitHub account
5. Click **"Add New Project"**
6. Select your `uthopia-parking` repository
7. Click **"Deploy"** — Vercel auto-detects Next.js
8. Your site will be live at `https://uthopia-parking.vercel.app`

### Option B — Deploy via Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Go into the project folder
cd uthopia-parking

# Install dependencies
npm install

# Deploy
vercel

# Follow the prompts — select your account and project name
```

## Run Locally

```bash
npm install
npm run dev
# Open http://localhost:3000
```

## Project Structure

```
uthopia-parking/
├── pages/
│   ├── _app.js          # App wrapper
│   ├── _document.js     # HTML document
│   └── index.js         # Main page
├── components/
│   ├── useParking.js    # State management
│   ├── utils.js         # Helper functions
│   ├── Dashboard.js     # Parking lot grid
│   ├── Records.js       # Session records table
│   ├── Revenue.js       # Revenue & rates
│   ├── Settings.js      # Configuration
│   ├── CheckInModal.js  # Check-in form
│   ├── CheckOutModal.js # Check-out receipt
│   ├── SpotInfoModal.js # Spot details
│   └── Toasts.js        # Notifications
├── styles/
│   └── globals.css      # All styles
├── vercel.json          # Vercel config
└── package.json
```
