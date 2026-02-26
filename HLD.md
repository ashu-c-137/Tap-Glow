# TapGlow — High-Level Design (HLD)

> **Version**: 2.1 | **Platform**: React Native (iOS + Android) | **Launch City**: Hyderabad, India

---

## 1. Product Overview

**TapGlow** is a **beauty & makeup services marketplace** that connects customers with verified makeup artists for at-home and salon-visit appointments. The app also includes an **e-commerce shop** for beauty products and a **training programs** section. The platform supports coupon-based promotions, multi-language support, and locality-based service discovery.

### Core Value Propositions
- **Premium**: Curated, high-quality makeup artists
- **Expert**: Verified professionals with portfolios
- **Verified**: Trust badges and rating system

---

## 2. System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        MA["📱 React Native App<br/>(Customer - iOS/Android)"]
        WA["🖥️ Admin Panel<br/>(Next.js Web App)"]
    end

    subgraph "API Gateway"
        NG["Nginx / Load Balancer"]
    end

    subgraph "Backend Services (Node.js)"
        AS["Auth Service"]
        US["User Service"]
        SS["Service Catalog Service"]
        BS["Booking Service"]
        PS["Payment Service"]
        NS["Notification Service"]
        SH["Shop / E-commerce Service"]
        RS["Review & Rating Service"]
        LS["Location Service"]
        MS["Media Service"]
        CS["Coupon Service"]
        TS["Training Service"]
    end

    subgraph "Data Layer"
        PG["PostgreSQL<br/>(Primary DB)"]
        RD["Redis<br/>(Cache + Sessions)"]
        S3["AWS S3 / Cloudinary<br/>(Media Storage)"]
    end

    subgraph "External Services"
        OTP["MSG91<br/>(OTP/SMS)"]
        PAY["Razorpay<br/>(Payments)"]
        FCM["Firebase Cloud Messaging<br/>(Push Notifications)"]
        MAP["Google Maps API<br/>(Location/Geocoding)"]
    end

    MA --> NG
    WA --> NG
    NG --> AS & US & SS & BS & PS & NS & SH & RS & LS & MS & CS & TS

    AS --> OTP
    PS --> PAY
    NS --> FCM
    LS --> MAP
    MS --> S3

    AS & US & SS & BS & PS & SH & RS & LS & CS & TS --> PG
    AS & SS & LS --> RD
```

---

## 3. Tech Stack

| Layer | Technology | Justification |
|-------|-----------|---------------|
| **Mobile App** | React Native (Expo) | Cross-platform, user is familiar with Expo |
| **Navigation** | React Navigation v6 | Industry standard for RN |
| **State Management** | Zustand + React Query | Lightweight global state + server state caching |
| **Backend Framework** | Node.js + NestJS | User preference, TypeScript, modular architecture |
| **Database** | PostgreSQL | Relational data, complex queries, ACID compliance |
| **Cache** | Redis | Session management, OTP storage, caching |
| **OTP Provider** | MSG91 | Indian-focused, cheap (₹0.20/OTP), reliable |
| **Payment Gateway** | Razorpay | Best for India, supports UPI/cards/wallets/netbanking |
| **Push Notifications** | Firebase Cloud Messaging | User preference, free, reliable |
| **Media Storage** | AWS S3 + CloudFront CDN | Scalable, fast delivery via CDN |
| **Maps & Location** | Google Maps Platform | Geocoding, address autocomplete, map display |
| **Admin Panel** | Next.js + Ant Design | Fast development, rich UI components |
| **File Upload** | Multer + Sharp | Image upload and optimization |
| **Email** | AWS SES / Resend | Transactional emails (receipts, confirmations) |
| **Monitoring** | Sentry + PM2 | Error tracking + process management |
| **CI/CD** | GitHub Actions | Automated builds and deployments |
| **Hosting** | AWS EC2 / ECS | Backend hosting |
| **App Deployment** | EAS Build (Expo) | OTA updates and app store builds |

---

## 4. Module Breakdown

### 4.1 Authentication Module
- Phone number + OTP based login (MSG91)
- No social login
- JWT access token + refresh token
- OTP expires in 5 minutes, max 3 retries
- Rate limiting on OTP requests

### 4.2 Home & Discovery Module
- Locality-based content (user selects/detects locality)
- Sections: Discount Banners, Discover Our Work, Our Services, Training Programs, Maestro Artists, Reviews
- "See More" deep-links to respective listing screens
- Search services by keyword

### 4.3 Service Catalog Module
- **Categories**: Bride & Groom Makeup, Wedding Packages, Party Makeup (and more managed by admin)
- **Sub-categories** via tabs within each category
- **Service Tiers**: Basic / Premium / Luxury with different price points
- **Service Detail**: Description, what's included, best-for tags, look & book deals, FAQs
- **Add-ons**: Hair Extensions, Eye Lashes, Nails Cleanup, Touch-up — shown as modal on "Add to Cart"

### 4.4 Booking & Appointment Module
- **Booking Flow**: Select Service → Add-ons Modal → Cart Review → Enter Details (Name, Email, Phone, Age, Gender) → Select Date & Time (based on artist availability) → Select Address → Apply Coupon → Pay → Confirmation
- **Service Types**: Appointment at Home / Salon Visit
- **Artist Assignment**: Based on availability + locality
- **Multiple Services**: User can add multiple services to a single booking
- **Appointment Management**: Upcoming / History tabs
- **Appointment Details**: Full bill summary (Item Total, Add-ons, GST, Grand Total)
- **Cancel**: Select services to cancel → Cancellation Reason (radio + text) → Confirmation
- **Reschedule**: Date picker → Time slot picker → Confirmation
- **Today Appointment**: Live tracking with assigned artist info, OTP verification for service start

### 4.5 Shop / E-commerce Module
- Beauty products catalog (foundations, lipsticks, etc.)
- Product cards with: image, brand, name, shade count, rating, price
- "Add to Cart" functionality
- Wishlist / saved items for shop products
- Shade variants per product
- Separate checkout flow from services (or combined cart)

### 4.6 Payment Module
- **Razorpay** integration (UPI, Credit/Debit Card, Net Banking, Wallets)
- Payment at time of booking (upfront)
- Bill breakdown: Item Total + Add-ons + GST & Taxes = Grand Total
- Refund processing on cancellation (admin-managed policy)
- Payment history in bookings

### 4.7 Artist Profile Module
- Public artist profile with: Name, Location, Experience, Rating, Work Done count
- **Three tabs**: Photos, Reels, About
- Photos: Grid gallery of work
- Reels: Video portfolio (vertical videos)
- About: Bio text
- "Book Appointment" from artist profile

### 4.8 User Profile Module
- **Profile Main**: Avatar, Name, Premium User badge, Joined date
- **Account Details**: Full Name, Email, Phone, Age, Gender (editable)
- **Bookings & Activity**: Links to appointment history
- **Notifications**: In-app notification center
- **Reviews & Ratings**: Past booking reviews with star rating + text
- **Saved Items**: Two tabs — Services / Shop products
- **Support & Settings**: Language, Terms & Conditions, Rate App, Share App, Privacy Policy, About Us, Version
- **Logout**

### 4.9 Address Management Module
- CRUD operations on saved addresses
- Address types: Home, Office, Custom
- Google Maps integration for location picking ("Our artist will come here" pin)
- Address form: House Number/Apartment, Floor/Flat Number, Landmark Location, Place's Name
- Default address selection
- Address selection during booking flow

### 4.10 Coupon & Promotions Module
- Coupon codes (e.g., WELCOME200)
- Unlock conditions (e.g., "Add items worth ₹200 to unlock")
- Discount display ("Get 50% OFF")
- "Apply Coupon" in booking checkout
- Admin-managed coupon CRUD with validity dates and usage limits

### 4.11 Review & Rating Module
- Post-service star rating (1-5)
- Text review
- Review displayed on home page "What People Say About Us"
- Artist-level ratings
- Review moderation by admin

### 4.12 Notification Module
- Firebase Push Notifications for:
  - Booking confirmation
  - Appointment reminders (24hr, 1hr before)
  - Artist assigned / on the way
  - Booking cancelled / rescheduled
  - Promotional offers
- In-app notification center

### 4.13 Training Programs Module
- Displayed on home screen
- "Limited Time Offer" badge
- "Get Trained with top Artists" tagline
- "Book Now" leads to inquiry/booking form
- Admin-managed training content

### 4.14 Multi-Language Module (i18n)
- Supported languages: English, Hindi, Spanish, French, Marathi, Telugu, Kannada
- Language selection in Settings
- i18n library integration (react-i18next)
- All static text externalized to language files
- RTL support if needed (for future Arabic, etc.)

### 4.15 Admin Panel (Web)
- **Dashboard**: Bookings overview, revenue, active users
- **Service Management**: CRUD categories, services, tiers, pricing, add-ons
- **Artist Management**: CRUD artist profiles, assign localities, availability
- **Booking Management**: View/manage all bookings, override cancellations/reschedules
- **Shop Management**: CRUD products, variants, inventory
- **User Management**: View users, manage premium status
- **Coupon Management**: Create/edit/expire coupons
- **Training Program Management**: Create/edit programs
- **Content Management**: Banners, "Our Work" gallery, testimonials
- **Review Moderation**: Approve/reject reviews
- **Reports & Analytics**: Revenue, popular services, artist performance
- **Location Management**: Add/edit cities and localities
- **Notification Broadcast**: Send promotional push notifications

---

## 5. User Flows

### 5.1 Onboarding & Auth Flow
```mermaid
flowchart LR
    A[Splash Screen] --> B[Onboarding / Logo]
    B --> C[Get Started<br/>Photo Collage]
    C --> D[Login<br/>Enter Phone]
    D --> E[OTP Verification]
    E --> F{First Time?}
    F -->|Yes| G[Complete Profile]
    F -->|No| H[Home Screen]
    G --> H
```

### 5.2 Service Booking Flow
```mermaid
flowchart TD
    A[Browse Services] --> B[Select Category<br/>Bride/Wedding/Party]
    B --> C[View Service Plans<br/>Basic/Premium/Luxury]
    C --> D[Service Detail Page]
    D --> E[Tap 'Add to Cart']
    E --> F[Add-ons Modal<br/>Select extras]
    F --> G[Cart Review<br/>Qty +/- / Gold Membership]
    G --> H[Apply Coupon]
    H --> I[Enter Details<br/>Name/Email/Phone/Age/Gender]
    I --> J[Select Date & Time<br/>Artist Availability]
    J --> K[Select Address<br/>Home/Salon]
    K --> L[Bill Summary<br/>Items + Add-ons + GST]
    L --> M[Pay via Razorpay]
    M --> N[Booking Confirmed<br/>Push Notification]
```

### 5.3 Appointment Management Flow
```mermaid
flowchart TD
    A[Appointments Tab] --> B{Upcoming / History}
    B -->|Upcoming| C[Booking Cards]
    C --> D[View Details]
    D --> E{Action}
    E -->|Cancel| F[Select Services to Cancel]
    F --> G[Cancellation Reason]
    G --> H[Booking Cancelled ✗]
    E -->|Reschedule| I[Select New Date]
    I --> J[Select New Time]
    J --> K[Booking Rescheduled ✓]
    E -->|Today| L[Today Appointment<br/>Artist Info + OTP]
```

### 5.4 Shop Flow
```mermaid
flowchart LR
    A[Shop Tab] --> B[Browse Products]
    B --> C[Product Detail]
    C --> D[Select Variant/Shade]
    D --> E[Add to Cart]
    E --> F[Cart Review]
    F --> G[Checkout + Pay]
```

---

## 6. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| **Availability** | 99.9% uptime |
| **Response Time** | API < 200ms (P95) |
| **App Launch Time** | < 2 seconds |
| **Concurrent Users** | 10K initially, scalable to 100K |
| **Image Loading** | CDN-backed, lazy loading, progressive JPEG |
| **Offline Support** | Cache home screen, saved items; queue actions |
| **Security** | JWT + refresh tokens, HTTPS, rate limiting, input validation |
| **Data Backup** | Daily automated PostgreSQL backups |
| **GDPR/Privacy** | User data deletion, privacy policy |
| **Scalability** | Horizontally scalable backend services |
| **Localization** | 7 languages at launch |

---

## 7. Deployment Architecture

```mermaid
graph TB
    subgraph "Mobile"
        iOS["App Store"]
        AND["Google Play"]
    end

    subgraph "CDN"
        CF["CloudFront"]
    end

    subgraph "App Server"
        LB["ALB / Nginx"]
        EC2A["EC2 / ECS Instance 1"]
        EC2B["EC2 / ECS Instance 2"]
    end

    subgraph "Data"
        RDS["RDS PostgreSQL<br/>(Primary + Read Replica)"]
        ELC["ElastiCache Redis"]
        S3B["S3"]
    end

    iOS & AND --> CF --> LB
    LB --> EC2A & EC2B
    EC2A & EC2B --> RDS & ELC & S3B
```

---

## 8. Assumptions & Decisions

> [!IMPORTANT]
> **Please review these assumptions. If any are incorrect, let me know and I'll update the documents.**

| # | Decision | Rationale |
|---|----------|-----------|
| 1 | **Razorpay** for payments | Most popular in India, supports UPI/cards/wallets, good developer experience |
| 2 | **MSG91** for OTP | India-focused, ₹0.18-0.20 per SMS, reliable, easy integration |
| 3 | **Upfront payment** at booking time | Standard for service marketplaces, reduces no-shows |
| 4 | **PostgreSQL** over MongoDB | Relational data model fits well (users → bookings → services → artists), ACID compliance for payments |
| 5 | **NestJS** over Express | Modular architecture, built-in TypeScript, better for large-scale apps |
| 6 | **Expo (managed)** for React Native | User has prior Expo experience, simplifies builds and OTA updates |
| 7 | **Shop is a full e-commerce** flow | Products with variants, cart, checkout, order tracking |
| 8 | **Training Programs** = inquiry/booking form | User submits interest, admin follows up |
| 9 | **Gold/Premium Membership** = subscription plan | Unlocks discounts and priority booking |
| 10 | **"Today Appointment" screen** = live service tracking | Shows assigned artist info + OTP for service verification |
| 11 | **Refunds** on cancellation are admin-managed | Based on cancellation policy (e.g., 24hr before = full, <24hr = partial) |
| 12 | **"Canadian"** in language list likely means "Kannada" | Assuming this is a typo in the Figma |

---

## 9. Open Questions for User

> [!WARNING]
> **I need clarification on these before finalizing the LLD:**

1. **Shop checkout** — Is the shop cart **separate** from service booking cart, or can users checkout beauty products + services together?
2. **Gold/Premium Membership** — I see "Get Gold/Membership" toggle in the checkout screen and "Premium User" badge on profile. What are the membership tiers, pricing, and benefits? Is it a monthly/annual subscription?
3. **Training Programs** — Is this just an inquiry form (name + phone + program interest → admin contacts back), or a full booking with payment?
4. **Artist assignment** — Is the artist automatically assigned by the system based on availability + locality, or does the customer choose a specific artist?
5. **Shop shipping** — For beauty products, do you need a shipping/delivery tracking flow? Which courier integration?
6. **Reels in artist profile** — Are these actual video files uploaded by artists, or embedded YouTube/Instagram reels?
7. **Referral system** — I see "Share App" in settings. Is this a simple share link, or a referral program with rewards?
8. **"Canadian" language** — Did you mean **Kannada**?

---

*Next: Low-Level Design (LLD) document with database schema, API specs, component architecture, and screen-level breakdown.*
