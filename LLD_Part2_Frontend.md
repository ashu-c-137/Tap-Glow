# TapGlow — Low-Level Design (LLD) — Part 2: Frontend & Architecture

> Navigation, Components, State Management, and Backend Module Structure

---

## 1. React Native Project Structure

```
tapglow-app/
├── app.json
├── src/
│   ├── api/                    # API client & endpoint hooks
│   │   ├── client.ts           # Axios instance + interceptors
│   │   ├── auth.api.ts
│   │   ├── services.api.ts
│   │   ├── bookings.api.ts
│   │   ├── artists.api.ts
│   │   ├── shop.api.ts
│   │   ├── addresses.api.ts
│   │   └── ...
│   ├── assets/                 # Fonts, icons, static images
│   │   ├── fonts/
│   │   ├── icons/
│   │   └── images/
│   ├── components/             # Reusable UI components
│   │   ├── common/             # Button, Input, Card, Modal, Badge
│   │   ├── home/               # BannerCarousel, ServiceCard, ArtistCard
│   │   ├── services/           # TierCard, AddonModal, FAQAccordion
│   │   ├── booking/            # DatePicker, TimeSlotGrid, BillSummary
│   │   ├── shop/               # ProductCard, ShadeSelector
│   │   ├── profile/            # ProfileHeader, MenuList
│   │   └── appointment/        # AppointmentCard, StatusBadge
│   ├── hooks/                  # Custom hooks
│   │   ├── useAuth.ts
│   │   ├── useLocation.ts
│   │   ├── useCart.ts
│   │   └── ...
│   ├── i18n/                   # Translations
│   │   ├── en.json
│   │   ├── hi.json
│   │   ├── te.json
│   │   └── ...
│   ├── navigation/             # React Navigation setup
│   │   ├── RootNavigator.tsx
│   │   ├── AuthStack.tsx
│   │   ├── MainTabs.tsx
│   │   ├── HomeStack.tsx
│   │   ├── ServicesStack.tsx
│   │   ├── ShopStack.tsx
│   │   ├── AppointmentStack.tsx
│   │   └── ProfileStack.tsx
│   ├── screens/                # Screen components
│   │   ├── auth/
│   │   ├── home/
│   │   ├── services/
│   │   ├── shop/
│   │   ├── booking/
│   │   ├── appointment/
│   │   ├── profile/
│   │   └── artist/
│   ├── store/                  # Zustand stores
│   │   ├── authStore.ts
│   │   ├── cartStore.ts
│   │   ├── locationStore.ts
│   │   └── settingsStore.ts
│   ├── theme/                  # Design tokens
│   │   ├── colors.ts
│   │   ├── typography.ts
│   │   ├── spacing.ts
│   │   └── index.ts
│   ├── types/                  # TypeScript interfaces
│   │   ├── user.ts
│   │   ├── service.ts
│   │   ├── booking.ts
│   │   └── ...
│   └── utils/                  # Helpers
│       ├── formatters.ts       # Currency, date, phone
│       ├── validators.ts
│       └── storage.ts          # AsyncStorage wrappers
```

---

## 2. Navigation Architecture

```mermaid
graph TD
    Root["Root Navigator"]
    Root --> Auth["Auth Stack"]
    Root --> Main["Main Tab Navigator"]

    Auth --> Splash
    Auth --> Onboarding
    Auth --> GetStarted["Get Started"]
    Auth --> Login
    Auth --> OTPScreen["OTP Verification"]

    Main --> HomeTab["🏠 Home"]
    Main --> ServicesTab["💇 Services"]
    Main --> ShopTab["🛍️ Shop"]
    Main --> ApptTab["📅 Appointment"]
    Main --> ProfileTab["👤 Profile"]

    HomeTab --> HomeScreen["Home Screen"]
    HomeTab --> OurWork["Our Work Gallery"]
    HomeTab --> ArtistProfile["Artist Profile"]
    HomeTab --> SearchScreen["Search"]

    ServicesTab --> CategoryList["Category Listing"]
    ServicesTab --> ServiceDetail["Service Detail"]
    ServicesTab --> BookingFlow["Booking Flow"]

    BookingFlow --> CartReview["Cart Review"]
    BookingFlow --> UserDetails["Enter Details + Date/Time"]
    BookingFlow --> AddressSelect["Address Selection"]
    BookingFlow --> CouponSelect["Apply Coupon"]
    BookingFlow --> PaymentScreen["Payment"]
    BookingFlow --> Confirmation["Booking Confirmed"]

    ShopTab --> ProductList["Product Listing"]
    ShopTab --> ProductDetail["Product Detail"]
    ShopTab --> ShopCart["Shop Cart"]
    ShopTab --> ShopCheckout["Shop Checkout"]

    ApptTab --> UpcomingList["Upcoming / History"]
    ApptTab --> ApptDetail["Appointment Details"]
    ApptTab --> CancelFlow["Cancel Booking"]
    ApptTab --> RescheduleFlow["Reschedule"]
    ApptTab --> CancelReason["Cancellation Reason"]
    ApptTab --> TodayAppt["Today Appointment"]

    ProfileTab --> ProfileMain["Profile Main"]
    ProfileTab --> AccountDetails["Account Details"]
    ProfileTab --> SavedItems["Saved Items"]
    ProfileTab --> ReviewsRatings["Reviews & Ratings"]
    ProfileTab --> WriteReview["Write Review"]
    ProfileTab --> NotificationList["Notifications"]
    ProfileTab --> SupportSettings["Support & Settings"]
    ProfileTab --> LanguageSelect["Language"]
    ProfileTab --> AddressMgmt["Address Management"]
    ProfileTab --> AddAddress["Add/Edit Address"]
    ProfileTab --> LocationPicker["Location Picker"]
```

---

## 3. Screen-by-Screen Component Breakdown

### 3.1 Auth Screens

| Screen | Key Components | Notes |
|--------|---------------|-------|
| **Splash** | Logo animation, loading indicator | Auto-navigate after 2s or token check |
| **Onboarding** | TapGlow logo, dark background | Single onboarding screen |
| **GetStarted** | Photo collage, "Premium Expert Verified" text, CTA button | Entry point |
| **Login** | Phone input, "Get OTP" button, custom numpad | Validate 10-digit Indian number |
| **OTP** | 4-box OTP input, "Verify" button, "Resend OTP?" timer, back arrow | Auto-submit on 4th digit, 30s resend cooldown |

### 3.2 Home Screen

| Section | Components | Data Source |
|---------|-----------|-------------|
| **Header** | Location selector (city + locality), cart icon | `locationStore` |
| **Search** | Search bar → navigates to Search screen | — |
| **Banners** | Horizontal carousel with auto-scroll, "Discount" badge | `GET /home/banners` |
| **Discover Our Work** | Horizontal scroll of images, "See More" | `GET /gallery` |
| **Our Services** | Horizontal scroll of category cards (image + name) | `GET /categories` |
| **Training Programs** | Card with "Limited Time Offer" badge, "Book Now" CTA | `GET /training-programs` |
| **Maestro Artists** | Horizontal scroll of artist cards (avatar, name, specializations, rating, "Book Appointment") | `GET /artists` |
| **Reviews** | Horizontal carousel of review cards (stars, text, user photo) | `GET /reviews` (testimonials) |
| **Footer** | "Made with love For India" + TapGlow logo | Static |

### 3.3 Service Screens

| Screen | Key Components |
|--------|---------------|
| **CategoryListing** | Top tabs (Party Makeup / Bride & Groom / Wedding Packages), hero banner per category, service tier cards with price and "Add to Cart" |
| **ServiceDetail** | Image, badges ("Basic Makeup"), description, "What's Included" list, "Best For" tags, "Look & Book Details" section, FAQs accordion, price + "Add to Cart" button |
| **AddonsModal** | Bottom sheet modal, list of addons with price + checkbox, "Continue" button |
| **CartReview** | Service items with qty (+/-), add-ons listed, "Get Gold/Membership" toggle, "Apply Coupon", appointment date/time, service type, address, total bill, "Pay Now" button |

### 3.4 Booking Flow Screens

| Screen | Key Components |
|--------|---------------|
| **UserDetails** | Form fields: Full Name, Email, Phone, Age, Gender dropdown |
| **DateTimePicker** | Horizontal date scroller (7 days), time slot grid (10:00 AM - 9:30 PM in 30-min slots), slots colored by availability |
| **AddressSelection** | Saved address cards (Home/Office) with radio select, "Add New Address" button, map preview |
| **AddNewAddress** | Google Maps view with draggable pin, "Enter Complete Address" form below map |
| **CouponScreen** | List of available coupons with code, discount, min-order, "APPLY COUPON" button |

### 3.5 Appointment Screens

| Screen | Key Components |
|--------|---------------|
| **AppointmentList** | "Upcoming" / "History" toggle tabs, appointment cards with date, services, status badges (Confirmed/Paid), "Reschedule" and "Cancel" buttons |
| **AppointmentDetail** | Full breakdown: date, service list with individual prices, addon details, Bill Summary (Item Total, Add-ons, GST, Grand Total, "To Pay"), address, date-time, "Reschedule" / "Cancel" buttons |
| **CancelBooking** | List of services with radio selection (select which to cancel), "Proceed" button |
| **CancelReason** | Radio list of predefined reasons + "Type Reason" free text input |
| **CancelConfirm** | Red ✗ icon, "Booking Cancelled!" message with booking details |
| **RescheduleScreen** | Date picker + time slot picker (same as booking flow), "Confirm Appointment" |
| **RescheduleConfirm** | Green ✓ icon, "Booking Rescheduled!" message |
| **TodayAppointment** | Artist card (name, rating, services completed), OTP display, appointment date/time, address, total bill, "Need help?" link |

### 3.6 Profile & Settings Screens

| Screen | Key Components |
|--------|---------------|
| **ProfileMain** | Avatar, name, "Premium User" badge, join date, menu list (Account, Bookings, Notifications, Reviews, Saved Items, Support, Logout) |
| **AccountDetails** | Editable form: avatar with edit icon, Full Name, Email, Phone (read-only), Age, Gender; "Save Details" button |
| **SavedItems** | "Services" / "Shop" toggle tabs; Services tab: service tier cards with "Details" + "Add to Cart"; Shop tab: product cards with wishlist heart |
| **ReviewsRatings** | List of past bookings with date, services, star rating, review text, "Write Your Review" button |
| **WriteReview** | Star rating selector, text area, "Recommend Everyone" submit button |
| **SupportSettings** | Menu: Language, Terms, Rate App, Share App, Privacy Policy, About Us, Version |
| **Language** | Radio list of languages |

### 3.7 Artist Profile Screen

| Tab | Components |
|-----|-----------|
| **Header** | Avatar, name, location, Experience/Rating/Work Done stats |
| **Photos** | Masonry grid of work photos |
| **Reels** | Vertical video grid (thumbnails) |
| **About** | Bio text paragraph |

### 3.8 Shop Screens

| Screen | Key Components |
|--------|---------------|
| **ProductList** | Grid of product cards (image, shade count badge, brand, name, rating, "Add to Cart") |
| **ProductDetail** | Image carousel, shade selector, description, reviews, "Add to Cart" |

---

## 4. State Management

### Zustand Stores

```typescript
// authStore.ts
interface AuthStore {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  setUser: (user: User) => void;
  setToken: (token: string) => void;
  logout: () => void;
}

// cartStore.ts (Service booking cart)
interface CartStore {
  services: CartService[];     // { serviceTierId, qty, price }
  addons: CartAddon[];         // { addonId, qty, price }
  coupon: Coupon | null;
  serviceType: 'home' | 'salon';
  appointmentDate: string | null;
  appointmentTime: string | null;
  addressId: string | null;
  artistId: string | null;
  addService: (service: CartService) => void;
  removeService: (tierId: string) => void;
  updateQty: (tierId: string, qty: number) => void;
  addAddon: (addon: CartAddon) => void;
  applyCoupon: (coupon: Coupon) => void;
  setDateTime: (date: string, time: string) => void;
  setAddress: (id: string) => void;
  getSubtotal: () => number;
  getAddonTotal: () => number;
  getGST: () => number;
  getGrandTotal: () => number;
  clearCart: () => void;
}

// locationStore.ts
interface LocationStore {
  cityId: number | null;
  cityName: string;
  localityId: number | null;
  localityName: string;
  setLocality: (city: City, locality: Locality) => void;
}

// settingsStore.ts
interface SettingsStore {
  language: string; // 'en', 'hi', 'te', etc.
  setLanguage: (lang: string) => void;
}
```

### React Query Hooks (Server State)

```typescript
// Key hooks for server data caching
useHomeData(localityId)          // Home screen sections
useCategories()                  // Service categories
useServicesByCategory(catId)     // Services list
useServiceDetail(serviceId)      // Single service with tiers, FAQs
useArtists(localityId)           // Artists list
useArtistProfile(artistId)       // Artist detail
useArtistSlots(artistId, date)   // Available time slots
useBookings(status)              // User's bookings
useBookingDetail(bookingId)      // Single booking
useProducts()                    // Shop products
useAddresses()                   // Saved addresses
useCoupons()                     // Available coupons
useNotifications()               // User notifications
useSavedItems(type)              // Saved services/products
useReviews()                     // User's reviews
```

---

## 5. Booking State Machine

```mermaid
stateDiagram-v2
    [*] --> confirmed : Payment Success
    confirmed --> in_progress : Artist starts (OTP verified)
    in_progress --> completed : Artist marks done
    confirmed --> cancelled : User cancels
    confirmed --> rescheduled : User reschedules
    rescheduled --> confirmed : New slot confirmed
    cancelled --> [*]
    completed --> [*]
```

---

## 6. NestJS Backend Module Structure

```
tapglow-backend/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── common/
│   │   ├── guards/           # JwtAuthGuard, RolesGuard
│   │   ├── decorators/       # @CurrentUser, @Roles
│   │   ├── filters/          # HttpExceptionFilter
│   │   ├── interceptors/     # TransformInterceptor, LoggingInterceptor
│   │   ├── pipes/            # ValidationPipe
│   │   └── dto/              # PaginationDto, BaseResponseDto
│   ├── config/
│   │   ├── database.config.ts
│   │   ├── redis.config.ts
│   │   ├── razorpay.config.ts
│   │   ├── msg91.config.ts
│   │   ├── s3.config.ts
│   │   └── firebase.config.ts
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.module.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── jwt.strategy.ts
│   │   │   └── dto/
│   │   ├── users/
│   │   │   ├── users.module.ts
│   │   │   ├── users.controller.ts
│   │   │   ├── users.service.ts
│   │   │   ├── entities/user.entity.ts
│   │   │   └── dto/
│   │   ├── services/
│   │   │   ├── services.module.ts
│   │   │   ├── categories.controller.ts
│   │   │   ├── services.controller.ts
│   │   │   ├── services.service.ts
│   │   │   ├── entities/ (category, service, tier, addon, faq)
│   │   │   └── dto/
│   │   ├── artists/
│   │   │   ├── artists.module.ts
│   │   │   ├── artists.controller.ts
│   │   │   ├── artists.service.ts
│   │   │   ├── entities/ (artist, availability, media)
│   │   │   └── dto/
│   │   ├── bookings/
│   │   │   ├── bookings.module.ts
│   │   │   ├── bookings.controller.ts
│   │   │   ├── bookings.service.ts
│   │   │   ├── entities/ (booking, booking_service, booking_addon)
│   │   │   └── dto/
│   │   ├── payments/
│   │   │   ├── payments.module.ts
│   │   │   ├── payments.controller.ts
│   │   │   ├── payments.service.ts
│   │   │   ├── razorpay.service.ts
│   │   │   ├── entities/payment.entity.ts
│   │   │   └── dto/
│   │   ├── shop/
│   │   │   ├── shop.module.ts
│   │   │   ├── products.controller.ts
│   │   │   ├── orders.controller.ts
│   │   │   ├── shop.service.ts
│   │   │   ├── entities/ (product, variant, order, order_item)
│   │   │   └── dto/
│   │   ├── addresses/
│   │   ├── coupons/
│   │   ├── reviews/
│   │   ├── notifications/
│   │   ├── locations/ (cities, localities)
│   │   ├── media/ (S3 upload service)
│   │   ├── training/
│   │   └── admin/
│   │       ├── admin.module.ts
│   │       ├── admin-dashboard.controller.ts
│   │       ├── admin-services.controller.ts
│   │       ├── admin-artists.controller.ts
│   │       ├── admin-bookings.controller.ts
│   │       ├── admin-shop.controller.ts
│   │       ├── admin-coupons.controller.ts
│   │       └── admin-users.controller.ts
│   └── database/
│       ├── migrations/
│       └── seeds/
├── test/
├── .env
├── docker-compose.yml       # PostgreSQL + Redis
└── package.json
```

---

## 7. Design Tokens (Theme)

```typescript
export const colors = {
  primary: '#1A1A2E',        // Dark navy (header/nav bg)
  secondary: '#D4A553',      // Gold/amber (accents, CTAs)
  accent: '#E8B931',         // Bright gold (badges, highlights)
  background: '#FFFFFF',     // White
  surface: '#FFF5E6',        // Light peach/cream (OTP bg, cards)
  text: '#1A1A1A',           // Near black
  textSecondary: '#666666',
  success: '#4CAF50',        // Green (confirmed, rescheduled)
  error: '#F44336',          // Red (cancelled)
  warning: '#FF9800',        // Orange (promo badges)
  border: '#E0E0E0',
  tabActive: '#D4A553',
  tabInactive: '#999999',
};

export const typography = {
  h1: { fontSize: 24, fontWeight: '700', fontFamily: 'Poppins-Bold' },
  h2: { fontSize: 20, fontWeight: '600', fontFamily: 'Poppins-SemiBold' },
  h3: { fontSize: 16, fontWeight: '600', fontFamily: 'Poppins-SemiBold' },
  body: { fontSize: 14, fontWeight: '400', fontFamily: 'Poppins-Regular' },
  caption: { fontSize: 12, fontWeight: '400', fontFamily: 'Poppins-Regular' },
  button: { fontSize: 16, fontWeight: '600', fontFamily: 'Poppins-SemiBold' },
  price: { fontSize: 18, fontWeight: '700', fontFamily: 'Poppins-Bold' },
};
```

---

*This completes the Low-Level Design. See [HLD.md](file:///C:/Users/agno3/.gemini/antigravity/brain/969ae7f8-64df-4d0d-9e96-a668c420c371/HLD.md) for the high-level overview and [LLD Part 1](file:///C:/Users/agno3/.gemini/antigravity/brain/969ae7f8-64df-4d0d-9e96-a668c420c371/LLD_Part1_Backend.md) for database schema and API endpoints.*
