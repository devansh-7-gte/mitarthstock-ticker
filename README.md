# Stock Ticker - Advanced Stock Trading & Options Analysis Platform

A modern full-stack web application for real-time stock market analysis, portfolio management, and options pricing with AI-powered recommendations.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Setup Instructions](#setup-instructions)
- [Project Structure](#project-structure)
- [Features](#features)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Database Models](#database-models)
- [Contributing](#contributing)

---

## 🎯 Project Overview

**Stock Ticker** is a comprehensive stock trading and options analysis platform that combines real-time market data visualization, portfolio management, and advanced options pricing calculations. The application provides users with professional-grade trading tools including:

- Real-time market dashboards with TradingView widgets
- Stock search and analysis
- Personal watchlists
- Advanced options pricing using PDE (Partial Differential Equation) solvers
- Risk analysis and recommendations
- User authentication and profile management
- Email notifications for market updates

---

## 🏗️ Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      Client Layer (Browser)                 │
│              React 19 + Next.js 15 + TypeScript             │
├─────────────────────────────────────────────────────────────┤
│  Pages/Components:                                          │
│  • Dashboard (TradingView Widgets)                         │
│  • Stock Search & Details                                  │
│  • Options Lab (Pricing & Analysis)                        │
│  • User Authentication (Sign Up/Sign In)                   │
└─────────────────────────────────────────────────────────────┘
                           ↓ (API Calls)
┌─────────────────────────────────────────────────────────────┐
│                   API Layer (Next.js)                       │
├─────────────────────────────────────────────────────────────┤
│  Endpoints:                                                 │
│  • /api/inngest          (Inngest Webhook)                 │
│  • /api/options/price    (Options Pricing)                 │
└─────────────────────────────────────────────────────────────┘
                           ↓ (Business Logic)
┌─────────────────────────────────────────────────────────────┐
│                 Services & Actions Layer                    │
├─────────────────────────────────────────────────────────────┤
│  • Authentication (better-auth)                            │
│  • Finnhub Integration (Stock Data)                        │
│  • Options Pricing (PDE Solver)                            │
│  • Inngest (Job Scheduling)                                │
│  • Email Service (Nodemailer)                              │
│  • Watchlist Management                                    │
└─────────────────────────────────────────────────────────────┘
                           ↓ (Data Operations)
┌─────────────────────────────────────────────────────────────┐
│              Data Layer (MongoDB + Mongoose)                │
├─────────────────────────────────────────────────────────────┤
│  Collections:                                               │
│  • Users (Authentication)                                  │
│  • Watchlists (User Stock Tracking)                        │
│  • Sessions (Auth Sessions)                                │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

```
User Action (Search/Trade) 
    ↓
React Component + Form
    ↓
Server Action / API Route
    ↓
Service Layer (Finnhub, Options Pricing, etc.)
    ↓
MongoDB Database
    ↓
Response back to UI
```

---

## 🛠️ Tech Stack

### Frontend
- **React** 19.1.0 - UI Library
- **Next.js** 15.5.2 - React Framework with SSR/SSG
- **TypeScript** 5+ - Type Safety
- **Tailwind CSS** 4 - Styling
- **Radix UI** - Accessible Component Library
- **React Hook Form** - Form Management
- **TradingView Widgets** - Market Data Visualization
- **Sonner** - Toast Notifications
- **Zod** - Schema Validation

### Backend
- **Next.js API Routes** - Server-side API
- **Node.js** - Runtime
- **better-auth** 1.3.34 - Authentication
- **Inngest** 3.40.1 - Background Jobs & Scheduling
- **Nodemailer** 7.0.6 - Email Service

### Database
- **MongoDB** 6.19.0 - NoSQL Database
- **Mongoose** 8.18.0 - ODM (Object Data Modeling)

### Additional Services
- **Finnhub API** - Stock Market Data
- **TradingView** - Market Widgets
- **Python** - PDE Option Pricing Service

---

## 📦 Requirements

### Prerequisites
- **Node.js**: v18.17 or higher
- **npm**: v9 or higher (or yarn/pnpm)
- **MongoDB**: v5.0 or higher (Local or Atlas Cloud)
- **Python**: v3.8+ (for PDE service - optional)

### External Services
- **Finnhub API Key** - Stock data provider (get at https://finnhub.io)
- **MongoDB Atlas Account** - Cloud database (or local MongoDB)
- **Email Service** - SMTP credentials for Nodemailer (Gmail, SendGrid, etc.)
- **Inngest Account** - Job scheduling platform (https://inngest.com)

---

## 💾 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/devansh-7-gte/mitarthstock-ticker.git
cd mitarthstock-ticker
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Verify Installation

```bash
npm run lint
```

---

## 🚀 Setup Instructions

### 1. Environment Variables Configuration

Create a `.env.local` file in the root directory:

```bash
cp .env.example .env.local  # if .env.example exists
```

Then populate `.env.local` with the following variables:

```env
# Database
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/stock_ticker?retryWrites=true&w=majority

# Authentication
BETTER_AUTH_SECRET=your_secret_key_min_32_chars
BETTER_AUTH_URL=http://localhost:3000

# Finnhub API (Stock Data)
FINNHUB_API_KEY=your_finnhub_api_key

# Inngest (Background Jobs)
INNGEST_SIGNING_KEY=your_inngest_signing_key
INNGEST_EVENT_KEY=your_inngest_event_key

# Email Service (Nodemailer)
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
EMAIL_FROM_NAME=Stock Ticker
EMAIL_FROM_EMAIL=noreply@stockticker.com

# Python Service (Optional)
PYTHON_SERVICE_URL=http://localhost:8000
```

### 2. MongoDB Setup

#### Option A: Local MongoDB
```bash
# Install MongoDB locally (Windows)
# Download from: https://www.mongodb.com/try/download/community

# Start MongoDB service
mongod
```

#### Option B: MongoDB Atlas (Cloud)
1. Create account at https://mongodb.com/cloud/atlas
2. Create a free cluster
3. Get connection string from Atlas dashboard
4. Update `MONGODB_URI` in `.env.local`

### 3. Finnhub API Setup

1. Visit https://finnhub.io and sign up (free tier available)
2. Get your API key from dashboard
3. Add to `.env.local`: `FINNHUB_API_KEY=your_key`

### 4. Inngest Setup (Optional for Background Jobs)

1. Create account at https://inngest.com
2. Create a new application
3. Get your signing and event keys
4. Add to `.env.local`

### 5. Email Service Setup (Optional)

**For Gmail:**
1. Enable 2-Factor Authentication on Gmail account
2. Generate App Password: https://myaccount.google.com/apppasswords
3. Use App Password as `EMAIL_PASSWORD` in `.env.local`

### 6. Verify Database Connection

```bash
npm run test:db
```

This will test the MongoDB connection and create necessary indexes.

---

## 📁 Project Structure

```
mitarthstock-ticker/
│
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Authentication pages (private routes)
│   │   ├── sign-in/page.tsx      # Sign In page
│   │   └── sign-up/page.tsx      # Sign Up page
│   │
│   ├── (root)/                   # Main application (authenticated)
│   │   ├── page.tsx              # Dashboard with market widgets
│   │   ├── stocks/[symbol]/      # Individual stock detail pages
│   │   └── options/page.tsx      # Options pricing & analysis
│   │
│   ├── api/                      # API Routes
│   │   ├── inngest/route.ts      # Inngest webhook endpoint
│   │   └── options/price/route.ts # Options pricing API
│   │
│   ├── layout.tsx                # Root layout
│   └── globals.css               # Global styles
│
├── components/                   # React Components
│   ├── Header.tsx                # Header/Navigation
│   ├── NavItems.tsx              # Navigation items
│   ├── SearchCommand.tsx         # Search functionality
│   ├── TradingViewWidget.tsx     # TradingView widget wrapper
│   ├── UserDropdown.tsx          # User menu
│   ├── WatchlistButton.tsx       # Watchlist management
│   │
│   ├── forms/                    # Form Components
│   │   ├── InputField.tsx
│   │   ├── SelectField.tsx
│   │   ├── CountrySelectField.tsx
│   │   └── FooterLink.tsx
│   │
│   ├── options/                  # Options-specific components
│   │   └── OptionPricingWorkspace.tsx
│   │
│   └── ui/                       # Shadcn UI components
│       ├── button.tsx
│       ├── dialog.tsx
│       ├── input.tsx
│       ├── select.tsx
│       └── ... (other UI components)
│
├── database/                     # Database configuration
│   ├── mongoose.ts               # MongoDB connection
│   └── models/
│       └── watchlist.model.ts    # Watchlist Mongoose schema
│
├── lib/                          # Utilities & Business Logic
│   ├── constants.ts              # App constants
│   ├── utils.ts                  # Helper functions
│   │
│   ├── actions/                  # Server Actions
│   │   ├── auth.actions.ts       # Authentication actions
│   │   ├── finnhub.actions.ts    # Finnhub API calls
│   │   ├── options.actions.ts    # Options related actions
│   │   ├── user.actions.ts       # User management actions
│   │   └── watchlist.actions.ts  # Watchlist CRUD operations
│   │
│   ├── better-auth/              # Authentication setup
│   │   └── auth.ts               # better-auth configuration
│   │
│   ├── finance/                  # Financial calculations
│   │   ├── math.ts               # Mathematical utilities
│   │   └── optionPricing.ts      # Black-Scholes pricing
│   │
│   ├── inngest/                  # Background job configuration
│   │   ├── client.ts             # Inngest client setup
│   │   ├── functions.ts          # Job functions
│   │   └── prompts.ts            # AI prompts for analysis
│   │
│   └── nodemailer/               # Email service
│       ├── index.ts              # Email configuration
│       └── templates.ts          # Email templates
│
├── middleware/                   # Next.js middleware
│   └── index.ts                  # Request middleware
│
├── hooks/                        # React Hooks
│   ├── useDebounce.ts            # Debounce hook
│   └── useTradingViewWidget.tsx  # TradingView widget hook
│
├── types/                        # TypeScript type definitions
│   ├── global.d.ts               # Global type definitions
│   └── options.ts                # Options pricing types
│
├── public/                       # Static assets
│   └── assets/
│       ├── icons/                # Icon files
│       └── images/               # Image files
│
├── scripts/                      # Utility scripts
│   └── test-db.mjs/ts            # Database testing script
│
├── python/                       # Python services
│   └── pde_service/
│       └── main.py               # PDE solver for options
│
├── docs/                         # Documentation
│   └── pde-option-recommendation.md # PDE solver documentation
│
├── Configuration Files
│   ├── package.json              # Node dependencies & scripts
│   ├── tsconfig.json             # TypeScript configuration
│   ├── next.config.ts            # Next.js configuration
│   ├── tailwind.config.ts        # Tailwind CSS configuration
│   ├── postcss.config.mjs        # PostCSS configuration
│   ├── eslint.config.mjs         # ESLint configuration
│   ├── components.json           # Shadcn UI configuration
│   └── .env.local                # Environment variables (create manually)
```

---

## ✨ Features

### Dashboard
- Real-time market overview using TradingView widgets
- Stock heatmap visualization
- Market news and stories feed
- Market quotes and indices

### Stock Search & Analysis
- Command palette search for quick stock lookup
- Detailed stock information pages
- Historical price data
- Finnhub integration for comprehensive data

### Watchlist Management
- Add/remove stocks to personal watchlist
- Track favorite stocks
- Quick access from dashboard

### Options Lab
- Advanced options pricing calculator
- Support for European call/put options
- Black-Scholes & PDE-based valuation models
- Greeks calculation (Delta, Gamma, Theta, Vega)
- Risk metrics and recommendations
- Mispricing alerts

### User Management
- Secure authentication with better-auth
- User registration and login
- Password management
- Session management
- User profile customization

### Background Jobs
- Inngest integration for scheduled tasks
- Daily market summary emails
- News notifications
- Data updates

---

## ⚙️ Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `MONGODB_URI` | ✅ | MongoDB connection string |
| `BETTER_AUTH_SECRET` | ✅ | Secret key for authentication (min 32 chars) |
| `BETTER_AUTH_URL` | ✅ | Base URL for auth (e.g., http://localhost:3000) |
| `FINNHUB_API_KEY` | ✅ | API key for Finnhub stock data |
| `INNGEST_SIGNING_KEY` | ❌ | Inngest signing key for job scheduling |
| `INNGEST_EVENT_KEY` | ❌ | Inngest event key |
| `EMAIL_USER` | ❌ | Email account for sending notifications |
| `EMAIL_PASSWORD` | ❌ | Email account password/app password |
| `EMAIL_FROM_NAME` | ❌ | Display name for emails |
| `EMAIL_FROM_EMAIL` | ❌ | Email sender address |
| `PYTHON_SERVICE_URL` | ❌ | URL for Python PDE service |

---

## 🎬 Running the Application

### Development Mode

```bash
# Install dependencies (if not already done)
npm install

# Start development server with Turbopack (faster)
npm run dev

# Application will be available at http://localhost:3000
```

### Production Build

```bash
# Build for production
npm build

# Start production server
npm start
```

### Code Quality

```bash
# Run ESLint
npm run lint

# Test database connection
npm run test:db
```

---

## 🔌 API Endpoints

### Options Pricing Endpoint

**POST** `/api/options/price`

Request:
```json
{
  "underlying_price": 100,
  "strike_price": 105,
  "time_to_expiry": 0.25,
  "risk_free_rate": 0.05,
  "volatility": 0.2,
  "dividend_yield": 0,
  "option_type": "call"
}
```

Response:
```json
{
  "price": 2.34,
  "delta": 0.65,
  "gamma": 0.02,
  "vega": 20.1,
  "theta": -0.05,
  "recommendation": "neutral"
}
```

### Inngest Webhook

**POST** `/api/inngest`

Triggered by background jobs for scheduled tasks like:
- Daily market summaries
- News notifications
- Data refreshes

---

## 📊 Database Models

### User Model (via better-auth)
- Email (unique, indexed)
- Password (hashed)
- Name
- Profile information
- Investment goals
- Risk tolerance
- Preferred industries

### Watchlist Model
```typescript
{
  userId: string (indexed)
  symbol: string (uppercase, trimmed, unique per user)
  company: string
  addedAt: Date
  timestamps: { createdAt, updatedAt }
}
```

---

## 🤝 Contributing

1. Create a feature branch (`git checkout -b feature/AmazingFeature`)
2. Commit changes (`git commit -m 'Add AmazingFeature'`)
3. Push to branch (`git push origin feature/AmazingFeature`)
4. Open a Pull Request

---

## 📝 License

This project is private and proprietary.

---

## 👤 Author

Devansh Gte - [@devansh-7-gte](https://github.com/devansh-7-gte)

---

## 🆘 Support & Troubleshooting

### MongoDB Connection Issues

```bash
# Check connection
npm run test:db

# Verify MONGODB_URI format
# Format: mongodb+srv://username:password@cluster.mongodb.net/dbname
```

### Port Already in Use

```bash
# Use different port
npm run dev -- -p 3001
```

### Build Errors

```bash
# Clear Next.js cache
rm -r .next

# Reinstall dependencies
rm -r node_modules package-lock.json
npm install

# Rebuild
npm run build
```

### Environment Variables Not Loading

- Ensure `.env.local` is in root directory
- Restart development server after changes
- Check for typos in variable names

---

## 📚 Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [MongoDB Documentation](https://docs.mongodb.com)
- [Finnhub API Docs](https://finnhub.io/docs/api)
- [better-auth Docs](https://better-auth.vercel.app)
- [Inngest Docs](https://www.inngest.com/docs)
- [TradingView Widget Docs](https://www.tradingview.com/pine-script-reference)

---

**Last Updated**: May 2026

For issues or questions, please open an issue on the GitHub repository.
