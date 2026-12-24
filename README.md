<<<<<<< HEAD
<div align="center">

# ⚡ Rock-Bit Crypto Exchange

### Next-Generation Cryptocurrency Portfolio Tracking, Spot Trading & Admin Control Platform

*Bridging real-time market data, interactive candlestick terminals, and stateful user administration into a unified Web3 ecosystem.*

[![Live App](https://img.shields.io/badge/🌐_Live_App-rock--bit--five.vercel.app-2563eb?style=for-the-badge)](https://rock-bit-five.vercel.app/)
&nbsp;
[![Next.js 16](https://img.shields.io/badge/Next.js-16.2-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
&nbsp;
[![Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
&nbsp;
[![TailwindCSS](https://img.shields.io/badge/Tailwind-v4-06b6d4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

<br/>

![Rock-Bit Home Interface](./public/assets/images/readme-home-ui.png)

</div>

---

## 📖 Table of Contents

- [✨ Overview](#-overview)
- [🌐 Live Platform](#-live-platform)
- [❌ The Problem & ✅ The Solution](#-the-problem---the-solution)
- [🚀 Key Features](#-key-features)
  - [👤 Customer Trading & Asset Ecosystem](#-customer-trading--asset-ecosystem)
  - [🛡️ Admin Dashboard & Control Center](#-admin-dashboard--control-center)
- [📦 Tech Stack & Architecture](#-tech-stack--architecture)
- [🛠️ Installation & Setup](#-installation--setup)
- [🚢 Production Deployment](#-production-deployment)
- [🤝 Contributing & License](#-contributing--license)

---

## ✨ Overview

**Rock-Bit** is an enterprise-grade cryptocurrency exchange, spot trading terminal, and user management platform built with **Next.js 16 (App Router)**, **React 19**, and **Tailwind CSS v4**. 

Designed with modern glassmorphism aesthetics, live Binance market data integration, and stateful administration workflows, Rock-Bit provides a seamless Web3 experience for both crypto traders and platform administrators.

---

## 🌐 Live Platform

* **Live Web Application:** [https://rock-bit-five.vercel.app](https://rock-bit-five.vercel.app/)
* **GitHub Repository:** [https://github.com/CoderGUY47/Rock-Bit](https://github.com/CoderGUY47/Rock-Bit)

---

## ❌ The Problem & ✅ The Solution

> **Crypto platforms require high performance, robust security, and distinct user vs admin workflows.**

| ❌ Traditional Bottlenecks | ✅ Rock-Bit's Solution |
| :--- | :--- |
| **Merged Admin/User Routes** creating security risks | Strict route isolation with `/admin-*` paths served via dedicated `DashboardShell` |
| **Static or Delayed Market Data** | Live price tickers, orderbooks, and interactive SVG candlestick charts |
| **Complex Asset Management** | Integrated Asset Hub with **Overview**, **Instant Internal Transfers**, and **Audit Logs** |
| **Basic User Management** | Stateful Admin User CRUD with SVG avatar pickers, status toggles, and user timelines |
| **Slow Mobile Response** | Mobile-first responsive grids, dark/light theme toggle, and standard `rounded-md` UI |

---

## 🚀 Key Features

### 👤 Customer Trading & Asset Ecosystem

- **📊 Live Spot & Exchange Terminals (`/spot`, `/exchange`)**: Interactive SVG candlestick charts, real-time order books, recent trades, and instant order placement (Limit, Market, Stop-Limit).
- **💼 Asset Center (`/assets/overview`, `/assets/transfer`, `/assets/history`)**:
  - **Overview**: Estimated total portfolio balance, asset allocation bars, and wallet distribution.
  - **Transfer**: Zero-fee instant transfers between Spot, Margin, Funding, and Futures wallets.
  - **History**: Searchable audit logs of deposits, withdrawals, transfers, and staking rewards.
- **👛 Multi-Wallet Hub (`/wallet`)**: PnL tracking, coin distribution charts, deposit & withdrawal actions.
- **🤖 Interactive 3D AI Assistant**: Floating 3D chatbot powered by Three.js and Gemini AI for market recommendations.
- **⚙️ Profile Security (`/profile`)**: 2FA verification, API Key creation with secret key masking, login history logs, and referral tracking.

---

### 🛡️ Admin Dashboard & Control Center


# RockBit-Nexus

A modern crypto trading platform with interactive trading interfaces, user management, wallet analytics, and an administrative dashboard.

## ✨ Key Features

### Admin Dashboard

- **Executive Analytics (`/admin-home`)**: Interactive Recharts graphs displaying User Growth, Trade Volume by Coin, Order Ratios, and Revenue Statistics.
- **User Management (`/admin-profile`)**: Add, Edit, Delete, Suspend/Activate users and manage KYC verification.
- 15 selectable custom SVG avatars.
- User activity timelines and interactive action menus.
- **Admin Markets (`/admin-markets`)**: Candlestick charts and spot market pairs switcher.
- **Checkout & Order Auditing**: Transaction history, fee tracking, and search filters.
- **Wallet Analytics (`/admin-wallet`)**: Deposit vs withdrawal graphs and per-user wallet breakdowns.

## 📦 Tech Stack

| Category | Technology |
|---|---|
| Frontend | Next.js 16, React 19 |
| Styling | Tailwind CSS v4 |
| Icons | Lucide React |
| Charts | Recharts |
| 3D Graphics | Three.js, React Three Fiber |
| Authentication | Better Auth |
| Database | Supabase PostgreSQL |
| Deployment | Vercel |

## 🛠️ Installation & Setup

### Prerequisites
- Node.js v18 or higher
- npm or yarn

### 1. Clone Repository

```bash
git clone https://github.com/munesha1/RockBit-Nexus.git
cd RockBit-Nexus
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Setup

Create a `.env.local` file in the root directory:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key

SUPABASE_URL=your_supabase_url
SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key
SUPABASE_SECRET_KEY=your_supabase_service_role_key

DATABASE_URL=your_postgres_database_url
BETTER_AUTH_SECRET=your_better_auth_secret
BETTER_AUTH_URL=http://localhost:3000
```

Never commit real API keys, passwords, or secret credentials.

### 4. Run Development Server

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

Admin dashboard: http://localhost:3000/admin-home

## 🚀 Production Build

```bash
npm run build
npm run start
```

Deploy using Vercel:

```bash
npx vercel
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

---

**Built with ❤️ by the RockBit-Nexus Team**
