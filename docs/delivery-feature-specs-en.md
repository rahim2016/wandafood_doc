# Technical Specifications — WandaFood Meal Delivery Feature

| Field | Details |
|---|---|
| **Document Version** | 1.0.0 |
| **Date** | 2026-03-31 |
| **Author** | rahim2016 |
| **Project** | WandaFood — Meal Delivery Feature |
| **Status** | Draft |

---

## 1. Introduction

### 1.1 Purpose
This document defines the technical specifications for the development of the **Meal Delivery Feature** within the WandaFood platform. It is intended to guide the development, QA, and product teams through the design, implementation, and integration requirements.

### 1.2 Background
WandaFood is a platform that connects users with nearby restaurants — enabling menu discovery, table reservations, and online ordering. The new delivery feature extends the platform by introducing a delivery driver layer, allowing customers to receive orders at their location.

### 1.3 Scope
This feature covers:
- A **Delivery Driver Mobile App** (iOS and Android)
- Extensions to the existing **Customer App**
- Extensions to the existing **Merchant App**
- **Administrator Dashboard** extensions
- **Backend API** services supporting delivery logistics

---

## 2. Stakeholders and Actors

| Actor | Description |
|---|---|
| **Customer** | End user who places a meal order and selects the delivery option |
| **Merchant** | Restaurant owner/operator who prepares the order for pickup |
| **Delivery Driver** | Registered driver who accepts and fulfills delivery orders |
| **Administrator** | System admin who manages drivers, fees, and orders |

---

## 3. System Architecture Overview

### 3.1 Technology Stack (Recommended)

| Layer | Technology |
|---|---|
| Mobile Apps | Flutter (cross-platform iOS and Android) or React Native |
| Backend API | Node.js (Express) / Django REST Framework / Laravel |
| Real-time | WebSocket (Socket.io) or Firebase Realtime DB |
| Database | PostgreSQL (relational) + Redis (caching/sessions) |
| Push Notifications | Firebase Cloud Messaging (FCM) + Apple Push Notification Service (APNs) |
| Maps and Geolocation | Google Maps SDK / Mapbox |
| QR Code | ZXing (Android) / CodeScanner (iOS) |
| MNO Wallet Integration | Orange Money API, MTN Mobile Money API |
| File Export | PDFKit/wkhtmltopdf and ExcelJS/openpyxl |
| Authentication | JWT with refresh token rotation |
| Storage | AWS S3 / Cloudinary (profile images) |

---

## 4. Feature Modules

### 4.1 Module 1 — Driver Registration and Account Management

#### 4.1.1 Registration Flow
1. Driver downloads the app from the Google Play Store or Apple App Store.
2. Driver creates an account (email, phone, password, full name, profile photo).
3. System assigns the DRIVER role upon successful registration.
4. Account remains inactive until activated by an Administrator.

#### 4.1.2 Commission Rules

| Condition | Driver Share | System Share |
|---|---|---|
| Driver owns delivery vehicle | 80% | 20% |
| Driver does not own delivery vehicle | 40% | 60% |

#### 4.1.3 Profile Management
- Edit name, phone number, profile photo
- Reset password (via current password or email OTP)
- Link/update MNO Wallet (Orange Money or MTN MoMo)
- Delete account (soft delete)

---

### 4.2 Module 2 — Delivery Order Lifecycle

#### 4.2.1 Order Statuses

| Status | Description |
|---|---|
| PENDING | Awaiting driver acceptance |
| IN_PROGRESS | Accepted by driver |
| COMPLETED | Delivery confirmed and closed |
| CANCELLED | Cancelled by admin or system policy |

#### 4.2.2 Order Acceptance Flow
1. Driver navigates to Orders > Awaiting Acceptance tab.
2. Driver taps an order to view its summary.
3. Driver taps "Accept Order".
4. System sets status to IN_PROGRESS, records driver_id and accepted_at timestamp.
5. Full order details are revealed (customer/merchant name, phone, geolocation).
6. Push notification sent to customer and merchant.

#### 4.2.3 Delivery Confirmation Flow

**Option A — QR Code Scan:**
1. Driver arrives at customer location.
2. Driver opens "Confirm Delivery" screen and activates QR scanner.
3. Customer presents QR code from their app.
4. Backend validates qr_code_token, sets status to COMPLETED, triggers financial settlement.

**Option B — Customer In-App Confirmation:**
1. Customer taps "Confirm Delivery" in their app.
2. Backend validates and updates status to COMPLETED.

---

### 4.3 Module 3 — Delivery Driver Mobile App

#### 4.3.1 App Navigation Structure

- Authentication (Login / Register)
- Tab 1: Home (Dashboard)
  - Total Active Orders count
  - Total Completed Orders count
  - Total Earnings
  - Total Commissions Earned
  - Recent Deliveries List (minimum 5 latest completed)
- Tab 2: Orders
  - Sub-tab: Awaiting Acceptance
  - Sub-tab: In Progress
  - Sub-tab: Completed Orders
- Tab 3: Profile
  - View/Edit Profile
  - MNO Wallet Settings
  - Transfer Commissions
  - Reset Password
  - Delete Account

#### 4.3.2 Dashboard UI Elements

| UI Element | Position | Description |
|---|---|---|
| App Name and Logo | Top Left | WandaFood branding |
| Profile Icon | Top Right | Navigates to Profile tab |
| Notification Bell | Top Right | Shows unread notification count |
| Active Orders Card | Body | Count of IN_PROGRESS orders |
| Completed Orders Card | Body | Count of COMPLETED orders |
| Total Earnings Card | Body | Sum of all driver commission payouts |
| Total Commissions Card | Body | Commission balance available for transfer |
| Recent Deliveries List | Body (bottom) | Minimum 5 most recent completed deliveries |

#### 4.3.3 Order Detail Screen Fields

| Field | Detail |
|---|---|
| Order ID | Unique reference |
| Customer Name | Full name |
| Customer Phone | Tappable to initiate native phone call |
| Customer Location | Tappable to open map with pin |
| Merchant Name | Full name / restaurant name |
| Merchant Phone | Tappable to initiate native phone call |
| Merchant Location | Tappable to open map with pin |
| Delivery Fee | Amount |
| Order Status | Current status badge |
| Action Button | Confirm Delivery (QR scan or customer confirmation) |

---

### 4.4 Module 4 — Geolocation and Real-Time Tracking

- Driver App broadcasts GPS coordinates every 5 seconds while delivery is IN_PROGRESS.
- Customer App and Merchant App display driver live location on an in-app map.
- Location updates sent via WebSocket or real-time pub/sub channel.
- Location tracking stops automatically when order status changes to COMPLETED or CANCELLED.
- Map features: live driver pin, route display, ETA, and call driver button.

---

### 4.5 Module 5 — QR Code System

- Backend generates a unique qr_code_token (UUID or HMAC-signed) upon order creation.
- Token encoded into a QR code image displayed in the Customer App.
- QR code is valid only for its specific order.
- Driver scans QR code to confirm delivery; backend validates and marks order COMPLETED.

---

### 4.6 Module 6 — Financial Settlement

#### 4.6.1 On Order Completion
- driver_commission = delivery_fee x driver commission rate
- system_commission = delivery_fee x system commission rate
- merchant_payout = order total amount minus system platform fee
- Amounts credited to respective ledgers and logged for audit.

#### 4.6.2 On Order Cancellation
- Same fee split logic applies.
- Amounts credited to driver, system, and merchant ledgers accordingly.

#### 4.6.3 Commission Transfer to MNO Wallet
- Driver initiates transfer from app specifying amount, provider (Orange Money or MTN MoMo), and wallet number.
- Backend validates balance, calls MNO API, deducts amount on success, and logs transaction.

---

### 4.7 Module 7 — Push Notifications

| Trigger Event | Recipients | Message |
|---|---|---|
| New delivery order (PENDING) | All available drivers | "New delivery order available near you!" |
| Driver accepts order | Customer, Merchant | "Your order has been picked up by [Driver Name]." |
| Driver arrives at merchant | Merchant | "Your delivery driver has arrived for pickup." |
| Order COMPLETED | Customer, Merchant, Driver | "Delivery completed successfully." |
| Order CANCELLED | Customer, Merchant, Driver | "Delivery order has been cancelled." |
| Commission transfer success | Driver | "Your transfer of [amount] was successful." |

---

### 4.8 Module 8 — Administrator Dashboard Extensions

#### 4.8.1 Delivery Orders Management

| Feature | Description |
|---|---|
| View all delivery orders | List with filters by status, date range, driver, merchant |
| Update order status | Admin can update status of any non-completed order |
| Export orders | Export to Excel (.xlsx) or PDF |

#### 4.8.2 Delivery Driver Management

| Feature | Description |
|---|---|
| View driver list | With status, commission rate, earnings summary |
| Activate / Deactivate driver | Toggle account status |
| Delete driver | Soft delete; retains historical records |
| Configure fee split | Set owns_vehicle flag to auto-apply commission rates |
| View driver commissions | Total commissions earned per driver |

---

## 5. API Endpoints Summary

### 5.1 Driver Auth and Profile

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/register | Driver registration |
| POST | /api/auth/login | Driver login |
| GET | /api/driver/profile | Get driver profile |
| PUT | /api/driver/profile | Update driver profile |
| POST | /api/driver/password/reset | Reset password |
| DELETE | /api/driver/account | Delete account (soft) |

### 5.2 Delivery Orders

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/delivery/orders?status=PENDING | List pending orders |
| GET | /api/delivery/orders?status=IN_PROGRESS | List in-progress orders |
| GET | /api/delivery/orders?status=COMPLETED | List completed orders |
| GET | /api/delivery/orders/{id} | Get order details |
| POST | /api/delivery/orders/{id}/accept | Accept a pending order |
| POST | /api/delivery/orders/{id}/confirm-qr | Confirm delivery via QR |
| POST | /api/delivery/orders/{id}/confirm-customer | Customer-side confirmation |

### 5.3 Geolocation

| Method | Endpoint | Description |
|---|---|---|
| WS | /ws/driver/location | Driver broadcasts live location |
| WS | /ws/order/{id}/track | Customer/Merchant subscribes to driver location |

### 5.4 Wallet and Finance

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/driver/wallet | Get wallet balance and transactions |
| POST | /api/driver/wallet/transfer | Transfer commissions to MNO Wallet |

### 5.5 Admin

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/admin/delivery/orders | List all delivery orders |
| PUT | /api/admin/delivery/orders/{id}/status | Update order status |
| GET | /api/admin/delivery/orders/export | Export to PDF or Excel |
| GET | /api/admin/drivers | List all drivers |
| PUT | /api/admin/drivers/{id} | Update driver |
| DELETE | /api/admin/drivers/{id} | Delete driver |
| GET | /api/admin/drivers/{id}/commissions | View driver commission summary |

---

## 6. Security Requirements

| Requirement | Detail |
|---|---|
| Authentication | JWT with access tokens (15 min) + refresh tokens (7 days) |
| Authorization | RBAC: CUSTOMER, MERCHANT, DRIVER, ADMIN |
| QR Code | Tokens must be HMAC-signed and single-use |
| HTTPS | All API communication must use TLS 1.2+ |
| Phone number masking | Masked until order is accepted |
| Data privacy | Driver location data purged/anonymized after order completion |
| MNO Wallet | Transfer requests require re-authentication |

---

## 7. Non-Functional Requirements

| Requirement | Target |
|---|---|
| API Response Time | 300ms or less for 95th percentile |
| Real-time Location Latency | 5 seconds or less end-to-end |
| App Availability | 99.9% uptime |
| Concurrent Drivers (initial) | Up to 500 concurrent active drivers |
| Push Notification Delivery | 10 seconds or less |
| Platforms | iOS 14+ and Android 8.0+ |

---

## 8. Out of Scope (v1.0)

- Multiple driver assignment to a single order
- Driver rating and review system
- Automated driver matching / dispatching algorithm
- In-app chat between driver, customer, and merchant
- Surge pricing for delivery fees
- Multi-language / localization support
- Driver earnings analytics and reporting charts

---

## 9. Open Questions and Assumptions

| # | Question / Assumption |
|---|---|
| 1 | Assumption: Existing WandaFood app has a working order system with order_id references. |
| 2 | Open: What is the cancellation policy — is a delivery fee charged if the driver has already accepted? |
| 3 | Open: Is driver location tracking opt-in or mandatory while a delivery is in progress? |
| 4 | Open: Should the driver be able to reject an accepted order? |
| 5 | Assumption: Only one driver can accept a given delivery order (first-come-first-served). |
| 6 | Open: What countries/regions will MNO wallet integration target first? |
| 7 | Open: Is there a maximum payout amount per transfer to MNO wallets? |

---

## 10. Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0.0 | 2026-03-31 | rahim2016 | Initial draft |