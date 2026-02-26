# TapGlow 💄✨

> **Beauty & Makeup Services Marketplace** — React Native App (iOS + Android)

TapGlow is a premium beauty and makeup services marketplace that connects customers with verified makeup artists for at-home and salon-visit appointments. The platform also includes an e-commerce shop for beauty products and professional training programs.

---

## 📱 Platform

- **Mobile App**: React Native (Expo) — iOS + Android
- **Admin Panel**: Next.js + Ant Design
- **Backend**: Node.js + NestJS (or Supabase direct for some services)
- **Database**: Supabase (PostgreSQL + Auth + Edge Functions + Storage)

## 🎯 Core Features

- 📞 Phone + OTP based authentication
- 💇 Service booking with multiple tiers (Basic / Premium / Luxury)
- 🎨 Verified makeup artist profiles with photo & video portfolios
- 📅 Appointment management (book, reschedule, cancel)
- 🛍️ E-commerce shop for beauty products
- 💳 Razorpay payments (UPI, Cards, Wallets, Net Banking)
- 🎟️ Coupon-based promotions
- 🌍 Multi-language support (7 languages)
- 📍 Locality-based service discovery
- 🎓 Training programs for aspiring artists

## 📋 Design Documentation

| Document | Description |
|----------|-------------|
| [**HLD.md**](./docs/HLD.md) | High-Level Design — System architecture, tech stack, module breakdown, user flows, NFRs, deployment |
| [**LLD_Backend.md**](./docs/LLD_Backend.md) | Low-Level Design (Backend) — Database schema, REST API endpoints, third-party integrations |
| [**LLD_Frontend.md**](./docs/LLD_Frontend.md) | Low-Level Design (Frontend) — Project structure, navigation, components, state management, theme |

## 🏗️ Architecture Overview

```
┌─────────────────┐     ┌─────────────────┐
│  React Native   │     │   Admin Panel    │
│  (Expo - Mobile)│     │   (Next.js)      │
└────────┬────────┘     └────────┬────────┘
         │                       │
         └───────────┬───────────┘
                     │
              ┌──────┴──────┐
              │  Nginx / LB  │
              └──────┬──────┘
                     │
         ┌───────────┴───────────┐
         │  NestJS Backend       │
         │  (Microservices)      │
         │  Auth │ Users │ ...   │
         └───────────┬───────────┘
                     │
    ┌────────┬───────┴────────┬──────────┐
    │        │                │          │
┌───┴──┐ ┌──┴───┐    ┌──────┴─┐  ┌────┴────┐
│Supa- │ │Redis │    │AWS S3  │  │External │
│ base │ │Cache │    │+ CDN   │  │Services │
└──────┘ └──────┘    └────────┘  └─────────┘
```

## 🚀 Getting Started

> 🚧 **Project is in design phase** — Implementation coming soon!

Check out the design documents in the [`/docs`](./docs) directory to understand the full system design.

## 📞 External Integrations

| Service | Purpose |
|---------|---------|
| **MSG91** | OTP / SMS verification |
| **Razorpay** | Payment gateway |
| **Firebase** | Push notifications (FCM) |
| **Google Maps** | Location & geocoding |
| **AWS S3 + CloudFront** | Media storage & CDN |

## 📄 License

This project is proprietary and confidential.

---

*Built with ❤️ by Ashutosh*
