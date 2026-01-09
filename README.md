# Trivib by Zefra

Trivib by Zefra is a peer-to-peer (P2P) trivia game platform that combines real-time gameplay, asynchronous challenges, AI-powered question generation, and token-based staking.  
Players can compete for in-app tokens, which can be converted to real money via **Paystack**, or play free demo matches. The game is built using **Next.js, Firebase, Firestore, and OpenRouter AI**, and is designed to be fast, interactive, and mobile-friendly.

`Note: This project is currently in development and is a property of Zefra LTD`

---

## Project Overview

Trivib allows players to test their knowledge in trivia across multiple subjects, compete with friends or global opponents, and earn tokens for winning matches. The platform supports multiple game modes, real-time updates via Firestore, and AI-generated trivia questions.  

From a development standpoint, the project is designed to be modular, scalable, and secure. Authentication, user profiles, and in-app currency are fully managed through Firebase and Paystack, while AI-generated questions are created dynamically at match start and stored temporarily.

Key pillars of the project:

1. **Peer-to-Peer Gameplay**: Matches can be live (real-time) or asynchronous (play-and-wait), with stakes securely locked in escrow until resolution.
2. **Token Economy**: Players stake in-app tokens, earn rewards, and pay a small system fee.
3. **AI-Powered Trivia**: OpenRouter AI generates unique questions on-the-fly to prevent repetition and maintain engagement.
4. **Cross-Platform Experience**: Progressive Web App (PWA) support allows installation on desktop or mobile, offline play in demo mode, and push notifications for async matches.

---

## Core Features

### Authentication & Profiles
- Secure signup and login with Firebase Auth (email/password and optional social login).
- Customizable profiles with username and avatar.
- Tracks player stats such as matches played, wins, losses, and tokens earned.

### Wallet & Token System
- Players can buy tokens using real money (₦1000 = 100 tokens).
- Token balances are displayed in the dashboard.
- Stakes for matches are locked in escrow until the match outcome is determined.
- System automatically deducts a **10% platform fee** from winnings.
- Players can deposit and withdraw tokens via Paystack.

### Game Modes
1. **Live 1v1 (Real-Time)**
   - Players challenge each other with selected subjects.
   - AI generates 10 unique questions per player.
   - 10-second timer per question with instant feedback.
   - Winner earns the pot minus a 10% fee.

2. **Async 1v1 (Play & Wait)**
   - Player A starts the match, Player B plays later.
   - Stakes remain locked until match completion.
   - Match creator can cancel unaccepted matches.

3. **Demo Mode**
   - Free-to-play with no stakes.
   - Ads integrated to monetize.
   - Can be played offline as a PWA.

4. **AI Mode**
   - Challenge an AI opponent 
   - Tokens staked and payouts occur if the player wins.

### Trivia Questions
- 10 fixed subject categories are available.
- AI generates 10 unique questions per match at the start.
- Questions are temporarily stored in Firestore and auto-deleted after the match ends.
- Match metadata (score, outcome, rewards) is retained permanently.

### Leaderboard
- Global leaderboard displaying top-ranked players.
- Tracks cumulative tokens won, win rate, and subjects played.
- Updated in real-time for live matches.

### Progressive Web App (PWA) Support
- Installable on mobile and desktop.
- Offline support for demo mode.
- Push notifications for asynchronous match reminders.

---

## Tech Stack

| Layer          | Technology | Notes |
|----------------|------------|-------|
| Frontend       | Next.js 14 (App Router), React, TailwindCSS | Uses client/server components for optimized performance and interactivity |
| Backend        | Firebase Auth + Firestore | Real-time database, authentication, and event triggers |
| AI Engine      | OpenRouter | Generates trivia questions dynamically for each match |
| Payments       | Paystack | Handles deposits and withdrawals of tokens in NGN |
| Email Service  | Nodemailer | Sends transactional emails such as registration, withdrawals, and game notifications |
| Deployment     | Vercel (frontend), Firebase Hosting/Functions (backend if needed) | Fullstack hosting with serverless functions for dynamic behavior |
| Extras         | PWA integration | Installable app experience, push notifications, offline demo mode |

---

## Email Notifications

Transactional emails are sent for key events in the app. Templates are implemented in Node.js using Nodemailer.  

| Event                | Recipient | Description |
|----------------------|-----------|------------|
| User Registration    | User      | Sends welcome email after successful signup |
| Password Reset       | User      | Sends reset password instructions |
| Deposit Success      | User      | Confirms deposit after Paystack webhook triggers |
| Withdrawal Request   | Admin     | Notifies admin to process withdrawal requests |
| Withdrawal Processed | User      | Confirms admin has processed user withdrawal |
| Game Invitation      | User      | Sent when another player invites them to a match |
| Game Accepted        | User      | Notifies user that opponent accepted the challenge |
| Game Result (Win)    | User      | Sent after game engine calculates winner and payout |
| Game Result (Loss)   | User      | Sent after game engine calculates loser |
| Game Result          | Admin     | Sent to admin for recordkeeping of stakes, winnings, and fees |

---

## Developer Notes

- **Frontend & Backend Integration**: Firebase real-time listeners handle live match updates, token balances, and leaderboard updates. The frontend is reactive and optimized for performance.
- **AI Integration**: OpenRouter AI is invoked at the start of each match to generate a dynamic set of questions. The questions are temporary and cleared after match resolution.
- **Token Management**: All token staking, escrow, and payouts are tracked in Firestore. System fees are calculated automatically on match resolution.
- **Security & Escrow**: Staked tokens cannot be withdrawn until matches are completed. User balances are verified against the backend before payouts.
- **Email & Notifications**: Nodemailer handles transactional emails; Firebase push notifications support asynchronous match reminders.

---

## Summary

Trivib is a **scalable, real-time trivia platform** that allows users to compete for tokens, challenge AI opponents, and participate in global leaderboards. The combination of **Next.js, Firebase, and OpenRouter AI** ensures a seamless, interactive experience with secure token management, real-time updates, and a mobile-friendly PWA interface.  

The project is designed to be modular, extensible, and maintainable, making it easy to introduce new game modes, subjects, or integrations in the future.
