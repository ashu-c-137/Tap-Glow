# TapGlow — Low-Level Design (LLD) — Part 1: Backend

> Database Schema, API Endpoints, and Integrations

---

## 1. Database Schema (PostgreSQL)

### ER Diagram

```mermaid
erDiagram
    users ||--o{ bookings : creates
    users ||--o{ addresses : has
    users ||--o{ reviews : writes
    users ||--o{ saved_items : saves
    users ||--o{ cart_items : has
    users ||--o{ shop_orders : places
    artists ||--o{ bookings : assigned
    artists ||--o{ artist_media : has
    artists ||--o{ artist_availability : has
    services ||--o{ service_tiers : has
    service_tiers ||--o{ booking_services : included_in
    service_categories ||--o{ services : contains
    addons ||--o{ booking_addons : included_in
    bookings ||--o{ booking_services : contains
    bookings ||--o{ booking_addons : has
    bookings ||--o{ payments : has
    coupons ||--o{ bookings : applied_to
    products ||--o{ product_variants : has
    products ||--o{ shop_order_items : ordered
    localities ||--o{ artists : serves
    cities ||--o{ localities : contains
```

### 1.1 Core Tables

```sql
-- Users
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    phone VARCHAR(15) UNIQUE NOT NULL,
    full_name VARCHAR(100),
    email VARCHAR(255),
    avatar_url TEXT,
    age INTEGER,
    gender VARCHAR(20),
    is_premium BOOLEAN DEFAULT false,
    premium_expires_at TIMESTAMPTZ,
    preferred_language VARCHAR(10) DEFAULT 'en',
    fcm_token TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Cities & Localities
CREATE TABLE cities (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    state VARCHAR(100),
    is_active BOOLEAN DEFAULT true
);

CREATE TABLE localities (
    id SERIAL PRIMARY KEY,
    city_id INTEGER REFERENCES cities(id),
    name VARCHAR(200) NOT NULL,
    lat DECIMAL(10,8),
    lng DECIMAL(11,8),
    is_active BOOLEAN DEFAULT true
);

-- Addresses
CREATE TABLE addresses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    label VARCHAR(50) DEFAULT 'Home', -- Home, Office, Other
    full_address TEXT NOT NULL,
    house_number VARCHAR(100),
    floor_flat VARCHAR(50),
    landmark TEXT,
    place_name VARCHAR(200),
    lat DECIMAL(10,8),
    lng DECIMAL(11,8),
    phone VARCHAR(15),
    is_default BOOLEAN DEFAULT false,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 1.2 Service Tables

```sql
-- Service Categories (Bride & Groom, Wedding, Party, etc.)
CREATE TABLE service_categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE,
    image_url TEXT,
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true
);

-- Services (within categories)
CREATE TABLE services (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category_id INTEGER REFERENCES service_categories(id),
    name VARCHAR(200) NOT NULL,
    slug VARCHAR(200),
    description TEXT,
    whats_included TEXT[], -- array of included items
    best_for TEXT[], -- Birthday parties, Professional, etc.
    image_url TEXT,
    gallery_urls TEXT[],
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Service Tiers (Basic/Premium/Luxury)
CREATE TABLE service_tiers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    service_id UUID REFERENCES services(id) ON DELETE CASCADE,
    tier_name VARCHAR(50) NOT NULL, -- Basic, Premium, Luxury
    description TEXT,
    includes TEXT[],
    price DECIMAL(10,2) NOT NULL,
    compare_price DECIMAL(10,2), -- strikethrough price
    image_url TEXT,
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true
);

-- Add-ons
CREATE TABLE addons (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    category_id INTEGER REFERENCES service_categories(id),
    is_active BOOLEAN DEFAULT true
);

-- FAQs for services
CREATE TABLE service_faqs (
    id SERIAL PRIMARY KEY,
    service_id UUID REFERENCES services(id) ON DELETE CASCADE,
    question TEXT NOT NULL,
    answer TEXT NOT NULL,
    sort_order INTEGER DEFAULT 0
);
```

### 1.3 Artist Tables

```sql
CREATE TABLE artists (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    full_name VARCHAR(100) NOT NULL,
    phone VARCHAR(15) UNIQUE NOT NULL,
    email VARCHAR(255),
    avatar_url TEXT,
    bio TEXT,
    experience_years INTEGER DEFAULT 0,
    total_work_done INTEGER DEFAULT 0,
    avg_rating DECIMAL(3,2) DEFAULT 0,
    total_reviews INTEGER DEFAULT 0,
    specializations TEXT[], -- Makeup, Skin, Hair
    is_verified BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE artist_localities (
    artist_id UUID REFERENCES artists(id) ON DELETE CASCADE,
    locality_id INTEGER REFERENCES localities(id),
    PRIMARY KEY (artist_id, locality_id)
);

CREATE TABLE artist_services (
    artist_id UUID REFERENCES artists(id) ON DELETE CASCADE,
    service_id UUID REFERENCES services(id),
    PRIMARY KEY (artist_id, service_id)
);

CREATE TABLE artist_availability (
    id SERIAL PRIMARY KEY,
    artist_id UUID REFERENCES artists(id) ON DELETE CASCADE,
    day_of_week INTEGER, -- 0=Sun, 6=Sat
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    slot_duration_min INTEGER DEFAULT 60,
    is_available BOOLEAN DEFAULT true
);

-- Photos & Reels
CREATE TABLE artist_media (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    artist_id UUID REFERENCES artists(id) ON DELETE CASCADE,
    media_type VARCHAR(10) NOT NULL, -- 'photo' or 'reel'
    media_url TEXT NOT NULL,
    thumbnail_url TEXT,
    sort_order INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 1.4 Booking Tables

```sql
CREATE TABLE bookings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_number VARCHAR(20) UNIQUE NOT NULL, -- e.g. TG-20261226-001
    user_id UUID REFERENCES users(id),
    artist_id UUID REFERENCES artists(id),
    address_id UUID REFERENCES addresses(id),
    coupon_id UUID REFERENCES coupons(id),
    service_type VARCHAR(20) DEFAULT 'home', -- 'home' or 'salon'
    appointment_date DATE NOT NULL,
    appointment_time TIME NOT NULL,
    status VARCHAR(30) DEFAULT 'confirmed',
    -- confirmed, in_progress, completed, cancelled, rescheduled
    service_otp VARCHAR(6), -- OTP for artist to start service
    item_total DECIMAL(10,2) NOT NULL,
    addon_total DECIMAL(10,2) DEFAULT 0,
    discount_amount DECIMAL(10,2) DEFAULT 0,
    gst_amount DECIMAL(10,2) DEFAULT 0,
    grand_total DECIMAL(10,2) NOT NULL,
    cancellation_reason TEXT,
    cancelled_at TIMESTAMPTZ,
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE booking_services (
    id SERIAL PRIMARY KEY,
    booking_id UUID REFERENCES bookings(id) ON DELETE CASCADE,
    service_tier_id UUID REFERENCES service_tiers(id),
    quantity INTEGER DEFAULT 1,
    unit_price DECIMAL(10,2) NOT NULL,
    total_price DECIMAL(10,2) NOT NULL
);

CREATE TABLE booking_addons (
    id SERIAL PRIMARY KEY,
    booking_id UUID REFERENCES bookings(id) ON DELETE CASCADE,
    addon_id UUID REFERENCES addons(id),
    quantity INTEGER DEFAULT 1,
    unit_price DECIMAL(10,2) NOT NULL,
    total_price DECIMAL(10,2) NOT NULL
);

CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_id UUID REFERENCES bookings(id),
    razorpay_order_id VARCHAR(100),
    razorpay_payment_id VARCHAR(100),
    razorpay_signature VARCHAR(255),
    amount DECIMAL(10,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'INR',
    status VARCHAR(20) DEFAULT 'pending',
    -- pending, authorized, captured, failed, refunded
    refund_amount DECIMAL(10,2),
    refund_id VARCHAR(100),
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 1.5 Shop / E-commerce Tables

```sql
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    brand VARCHAR(100),
    description TEXT,
    base_price DECIMAL(10,2) NOT NULL,
    image_url TEXT,
    total_shades INTEGER DEFAULT 0,
    avg_rating DECIMAL(3,2) DEFAULT 0,
    total_reviews INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE product_variants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    shade_name VARCHAR(100),
    shade_color_hex VARCHAR(7),
    price DECIMAL(10,2) NOT NULL,
    stock INTEGER DEFAULT 0,
    sku VARCHAR(50) UNIQUE,
    image_url TEXT
);

CREATE TABLE shop_orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_number VARCHAR(20) UNIQUE NOT NULL,
    user_id UUID REFERENCES users(id),
    address_id UUID REFERENCES addresses(id),
    subtotal DECIMAL(10,2),
    shipping DECIMAL(10,2) DEFAULT 0,
    tax DECIMAL(10,2) DEFAULT 0,
    total DECIMAL(10,2),
    status VARCHAR(20) DEFAULT 'pending',
    -- pending, confirmed, shipped, delivered, cancelled
    razorpay_order_id VARCHAR(100),
    razorpay_payment_id VARCHAR(100),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE shop_order_items (
    id SERIAL PRIMARY KEY,
    order_id UUID REFERENCES shop_orders(id) ON DELETE CASCADE,
    product_id UUID REFERENCES products(id),
    variant_id UUID REFERENCES product_variants(id),
    quantity INTEGER DEFAULT 1,
    unit_price DECIMAL(10,2),
    total_price DECIMAL(10,2)
);
```

### 1.6 Supporting Tables

```sql
CREATE TABLE reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    booking_id UUID REFERENCES bookings(id),
    artist_id UUID REFERENCES artists(id),
    rating INTEGER CHECK (rating BETWEEN 1 AND 5),
    review_text TEXT,
    is_approved BOOLEAN DEFAULT false,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE coupons (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code VARCHAR(50) UNIQUE NOT NULL,
    discount_type VARCHAR(10) NOT NULL, -- 'percent' or 'flat'
    discount_value DECIMAL(10,2) NOT NULL,
    min_order_amount DECIMAL(10,2) DEFAULT 0,
    max_discount DECIMAL(10,2),
    usage_limit INTEGER,
    used_count INTEGER DEFAULT 0,
    valid_from TIMESTAMPTZ,
    valid_until TIMESTAMPTZ,
    is_active BOOLEAN DEFAULT true
);

CREATE TABLE saved_items (
    id SERIAL PRIMARY KEY,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    item_type VARCHAR(20) NOT NULL, -- 'service' or 'product'
    service_tier_id UUID REFERENCES service_tiers(id),
    product_id UUID REFERENCES products(id),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, item_type, service_tier_id, product_id)
);

CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(200),
    body TEXT,
    type VARCHAR(50), -- booking_confirmed, reminder, promo, etc.
    data JSONB, -- metadata (booking_id, deep link, etc.)
    is_read BOOLEAN DEFAULT false,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE banners (
    id SERIAL PRIMARY KEY,
    title VARCHAR(200),
    image_url TEXT NOT NULL,
    deep_link TEXT,
    city_id INTEGER REFERENCES cities(id),
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    starts_at TIMESTAMPTZ,
    ends_at TIMESTAMPTZ
);

CREATE TABLE training_programs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(200) NOT NULL,
    description TEXT,
    image_url TEXT,
    price DECIMAL(10,2),
    is_limited_offer BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true
);

CREATE TABLE training_inquiries (
    id SERIAL PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    program_id UUID REFERENCES training_programs(id),
    status VARCHAR(20) DEFAULT 'pending', -- pending, contacted, enrolled
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE gallery_items (
    id SERIAL PRIMARY KEY,
    category_id INTEGER REFERENCES service_categories(id),
    image_url TEXT NOT NULL,
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true
);
```

---

## 2. REST API Endpoints

### 2.1 Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/send-otp` | Send OTP to phone `{phone}` |
| POST | `/api/v1/auth/verify-otp` | Verify OTP `{phone, otp}` → JWT tokens |
| POST | `/api/v1/auth/refresh` | Refresh access token `{refreshToken}` |
| POST | `/api/v1/auth/logout` | Revoke tokens |

### 2.2 Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/users/me` | Get current user profile |
| PUT | `/api/v1/users/me` | Update profile (name, email, age, gender, avatar) |
| PUT | `/api/v1/users/me/fcm-token` | Update FCM token |
| PUT | `/api/v1/users/me/language` | Update language preference |
| DELETE | `/api/v1/users/me` | Delete account |

### 2.3 Home & Discovery
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/home?locality_id=` | Home screen data (banners, sections) |
| GET | `/api/v1/home/banners?city_id=` | Active banners |
| GET | `/api/v1/gallery?category_id=` | "Our Work" gallery images |
| GET | `/api/v1/search?q=&locality_id=` | Search services & artists |

### 2.4 Services
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/categories` | All service categories |
| GET | `/api/v1/categories/:id/services` | Services in a category |
| GET | `/api/v1/services/:id` | Service detail with tiers, FAQs |
| GET | `/api/v1/services/:id/addons` | Available add-ons for a service |

### 2.5 Artists
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/artists?locality_id=` | List artists by locality |
| GET | `/api/v1/artists/:id` | Artist profile (bio, stats) |
| GET | `/api/v1/artists/:id/media?type=` | Artist photos/reels |
| GET | `/api/v1/artists/:id/reviews` | Artist reviews |
| GET | `/api/v1/artists/:id/slots?date=` | Available time slots |

### 2.6 Bookings
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/bookings` | Create booking (services, addons, address, date, time, coupon) |
| GET | `/api/v1/bookings?status=upcoming` | User's bookings (upcoming/history) |
| GET | `/api/v1/bookings/:id` | Booking details with bill summary |
| POST | `/api/v1/bookings/:id/cancel` | Cancel booking `{service_ids[], reason}` |
| POST | `/api/v1/bookings/:id/reschedule` | Reschedule `{new_date, new_time}` |
| GET | `/api/v1/bookings/:id/today` | Today's appointment (artist, OTP) |

### 2.7 Payments
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/payments/create-order` | Create Razorpay order `{booking_id}` |
| POST | `/api/v1/payments/verify` | Verify payment `{razorpay_order_id, payment_id, signature}` |
| POST | `/api/v1/payments/refund` | Initiate refund `{payment_id}` |

### 2.8 Addresses
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/addresses` | User's saved addresses |
| POST | `/api/v1/addresses` | Create address |
| PUT | `/api/v1/addresses/:id` | Update address |
| DELETE | `/api/v1/addresses/:id` | Delete address |
| PUT | `/api/v1/addresses/:id/default` | Set as default |

### 2.9 Coupons
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/coupons` | Available coupons |
| POST | `/api/v1/coupons/validate` | Validate coupon `{code, order_amount}` |

### 2.10 Reviews
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/reviews` | Submit review `{booking_id, rating, text}` |
| GET | `/api/v1/reviews/me` | User's past reviews |

### 2.11 Shop
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/products` | List products |
| GET | `/api/v1/products/:id` | Product detail with variants |
| POST | `/api/v1/shop/cart` | Add to shop cart |
| GET | `/api/v1/shop/cart` | Get shop cart |
| POST | `/api/v1/shop/orders` | Create shop order |
| GET | `/api/v1/shop/orders` | User's shop orders |

### 2.12 Saved Items
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/saved?type=service` | Get saved items |
| POST | `/api/v1/saved` | Save item `{type, id}` |
| DELETE | `/api/v1/saved/:id` | Remove saved item |

### 2.13 Notifications
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/notifications` | User's notifications |
| PUT | `/api/v1/notifications/:id/read` | Mark as read |
| PUT | `/api/v1/notifications/read-all` | Mark all as read |

### 2.14 Misc
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/cities` | Active cities |
| GET | `/api/v1/cities/:id/localities` | Localities in city |
| GET | `/api/v1/training-programs` | Active programs |
| POST | `/api/v1/training-inquiries` | Submit inquiry |

---

## 3. Third-Party Integration Details

### 3.1 MSG91 (OTP)
```
POST https://control.msg91.com/api/v5/otp
Headers: authkey: <API_KEY>
Body: { template_id, mobile, otp_length: 4, otp_expiry: 5 }

POST https://control.msg91.com/api/v5/otp/verify
Body: { mobile, otp }
```
- **Rate limit**: Max 3 OTP requests per phone per 10 minutes
- **Redis storage**: `otp:{phone}` → `{otp, attempts, expires_at}` TTL 300s

### 3.2 Razorpay (Payments)
```
Flow:
1. Backend: POST /v1/orders → razorpay_order_id
2. App: Open Razorpay checkout with order_id
3. App: Send payment_id + signature to backend
4. Backend: Verify signature using HMAC SHA256
5. Backend: Capture payment → update booking status
```
- **Webhook**: `payment.captured`, `payment.failed`, `refund.processed`
- **Test mode**: Use Razorpay test keys in development

### 3.3 Firebase Cloud Messaging
```
Trigger points:
- booking_confirmed → "Your booking #{id} is confirmed for {date}"
- reminder_24h → "Your appointment is tomorrow at {time}"
- reminder_1h → "Your artist is arriving in 1 hour"
- artist_assigned → "Artist {name} has been assigned"
- booking_cancelled → "Your booking has been cancelled"
- booking_rescheduled → "Your booking has been rescheduled"
- promo → custom marketing messages
```

### 3.4 Google Maps Platform
- **Maps SDK for React Native**: Display maps in address picker
- **Geocoding API**: Convert lat/lng to address
- **Places Autocomplete**: Address search suggestions

### 3.5 AWS S3 (Media Storage)
```
Buckets:
- tapglow-avatars/       → user & artist profile photos
- tapglow-services/      → service images & galleries
- tapglow-artist-media/  → artist photos & reels
- tapglow-products/      → shop product images
- tapglow-banners/       → promotional banners

Upload flow: App → Pre-signed URL from API → Direct S3 upload → Save URL in DB
CDN: CloudFront distribution for fast delivery
```

---

*Continued in LLD Part 2 → Frontend Architecture, Component Breakdown, Navigation, State Management*
