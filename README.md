# 🎓 Campus Delivery

> **Fast, reliable delivery right inside your campus.**
> One number. One OTP. Done.

Campus Delivery is a premium, responsive web application designed for on-campus food and product delivery. The application connects campus residents (customers) with verified student delivery partners to facilitate quick deliveries from campus spots (canteens, cafes, bakeries) right to hostel rooms, academic blocks, or common venues.

Developed by **TAKSH PAL** — *feat: order delivery otp system*.

---

## 🛠️ Tech Stack

- **Frontend & Routing:** Next.js 14 (App Router), React 18, Tailwind CSS, Framer Motion (for premium micro-animations)
- **Database & ODM:** MongoDB, Mongoose
- **Payment Processing:** PayU Payment Gateway Integration (`payu-websdk`)
- **Real-Time Notifications:** Web Push Protocol (`web-push` library & browser Service Workers)
- **Phone Verification:** Passwordless phone verification via `phone.email` (OTP sign-in widget)

---

## 📦 Directory Structure

```text
Campus-Delivery-main/
├── app/
│   ├── [college]/                   # Dynamic routing for college locations
│   │   ├── [venue]/                 # Dynamic routing for food spots inside colleges
│   │   │   └── page.jsx             # Menu selection and cart builder
│   │   └── page.jsx                 # Venue selection page
│   ├── api/                         # Backend Serverless API endpoints
│   │   ├── Create/                  # Order creation endpoint
│   │   ├── check-verification/      # Checks if delivery partner is verified
│   │   ├── delivery-person/         # Earnings and delivery partner routes
│   │   ├── orders/                  # Orders manipulation (pending, accepted, status, id)
│   │   ├── payment-gateway/         # PayU initiation, redirect, and verification endpoints
│   │   ├── verify-phone/            # Phone.email callback verifying phone and upserting user
│   │   └── web-push/                # Web Push subscription registration
│   ├── cart/                        # Checkout page (payment method select & bill summary)
│   ├── components/                  # Shared React components (Receipt, SignButton, loader)
│   ├── delivery-home/               # Delivery partner dashboard
│   ├── details/                     # Address details gathering form
│   ├── home/                        # College selection landing
│   ├── role-selection/              # Role assignment routing (Customer vs. Delivery Partner)
│   ├── signup/                      # Profile completion form (name, email, phone)
│   ├── layout.js                    # Global layout configuration
│   └── globals.css                  # Tailwinds directives and custom styles
├── lib/                             # Core utilities and library config
│   ├── db.js                        # Cached MongoDB Mongoose connection
│   ├── paymentGateway.js            # PayU client setup (sandbox vs. production environments)
│   └── push.js                      # Web Push subscription registration & client notifications trigger
├── models/                          # Mongoose database models
│   ├── order.js                     # Order structure, statuses, address object & OTP storage
│   └── user.js                      # User profile, verified state & web push metadata
├── public/                          # Static assets and background worker scripts
│   ├── sw.js                        # Background Service Worker for push notifications
│   ├── items.json                   # Product catalog & pricing details
│   ├── images/                      # App logos and design resources
│   └── places/                      # High quality visual cues of campus landmarks
├── generateVapidKeys.js             # Utility to generate VAPID keys for push notifications
├── package.json                     # Project manifest and scripts
├── tailwind.config.js               # Tailwind styling definitions
└── README.md                        # Project documentation (this file)
```

---

## 📐 System Architecture

The following diagram illustrates the relationship between the client-side screens, serverless backend API endpoints, the database layer, and third-party services.

![System Architecture](public/images/architecture.png)

<details>
<summary><b>Show Mermaid Source</b></summary>

```mermaid
graph TD
    classDef client fill:#FFD54F,stroke:#000,stroke-width:2px,color:#000;
    classDef api fill:#FFB74D,stroke:#000,stroke-width:2px,color:#000;
    classDef db fill:#81C784,stroke:#000,stroke-width:2px,color:#000;
    classDef thirdParty fill:#64B5F6,stroke:#000,stroke-width:2px,color:#000;

    subgraph Client ["Client Side (Next.js Frontend)"]
        Landing["Landing Page / Login (/)"]:::client
        Role["Role Selection (/role-selection)"]:::client
        CustomerHome["College Selection (/home)"]:::client
        VenueMenu["Venue Menu (/[college]/[venue])"]:::client
        CartCheckout["Cart & Checkout (/cart)"]:::client
        ReceiptTrack["Receipt & Tracking (/receipt)"]:::client
        DeliveryDashboard["Delivery Dashboard (/delivery-home)"]:::client
        SW["Service Worker (sw.js)"]:::client
    end

    subgraph API ["Serverless API Layer (Next.js Backend)"]
        VerifyPhone["Verify Phone (/api/verify-phone)"]:::api
        CheckVerification["Check Verification (/api/check-verification)"]:::api
        CreateOrder["Create Order (/api/Create)"]:::api
        InitPayment["Initiate Payment (/api/payment-gateway/initiate)"]:::api
        VerifyPayment["Verify Payment (/api/payment-gateway/verify)"]:::api
        RedirectPayment["Redirect Handler (/api/payment-gateway/redirect)"]:::api
        GetOrder["Get Order Details (/api/orders/[id])"]:::api
        PendingOrders["Get Pending Orders (/api/orders/pending)"]:::api
        AcceptedOrders["Get Accepted Orders (/api/orders/accepted)"]:::api
        UpdateStatus["Update Order Status (/api/orders/status)"]:::api
        WebPushSub["Web Push Subscriptions (/api/web-push/subscription)"]:::api
        Earnings["Delivery Earnings (/api/delivery-person/earnings)"]:::api
    end

    subgraph Database ["Database Layer"]
        MongoDB[("MongoDB Database")]:::db
        UserCollection["Users Collection (User Schema)"]:::db
        OrderCollection["Orders Collection (Order Schema)"]:::db
    end

    subgraph Services ["Third-Party Integrations"]
        PhoneEmail["Phone.email service"]:::thirdParty
        PayUGateway["PayU Payment Gateway"]:::thirdParty
    end

    Landing -->|1. Sign in| PhoneEmail
    PhoneEmail -->|2. Verify Callback| VerifyPhone
    VerifyPhone -->|3. Upsert User| UserCollection
    
    Role -->|Check status| CheckVerification
    CheckVerification -->|Read User| UserCollection
    
    VenueMenu -->|Save Cart| CartCheckout
    CartCheckout -->|4. Create Order| CreateOrder
    CreateOrder -->|5. Insert Order| OrderCollection
    
    CartCheckout -->|6. Initiate Payment| InitPayment
    InitPayment -->|7. Generate Form| PayUGateway
    PayUGateway -->|8. Process & Callback| RedirectPayment
    RedirectPayment -->|9. Update Status to PAID| OrderCollection
    RedirectPayment -->|10. Send Notification| SW
    
    DeliveryDashboard -->|Fetch Orders| PendingOrders
    DeliveryDashboard -->|Fetch Accepted| AcceptedOrders
    DeliveryDashboard -->|Update Status / OTP| UpdateStatus
    DeliveryDashboard -->|Register Sub| WebPushSub
    
    PendingOrders -->|Read orders| OrderCollection
    AcceptedOrders -->|Read orders| OrderCollection
    UpdateStatus -->|Update state / OTP verification| OrderCollection
    WebPushSub -->|Save Subscription info| UserCollection
    Earnings -->|Calculate Partner Earnings| OrderCollection
```

</details>

---

## ⚡ Core Workflows & Sequences

### 1. Checkout, Payment, & Push Notification Flow

This sequence diagrams the customer ordering process, utilizing the **PayU Web SDK** form generation, automatic redirect mechanism, and immediate notification dispatch via **Web Push** to verified on-campus riders.

![Checkout, Payment, & Push Notification Flow](public/images/ordering_flow.png)

<details>
<summary><b>Show Mermaid Source</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer
    participant Frontend as Client (React/Next.js)
    participant Backend as API Route (/api)
    participant DB as MongoDB
    participant PayU as PayU Payment Gateway
    participant RiderSW as Delivery Partner SW

    Customer->>Frontend: Select items & Checkout
    Frontend->>Backend: POST /api/Create (Order Data)
    Backend->>DB: Save Order (Status: PLACED)
    DB-->>Backend: Return Order Object with orderId
    Backend-->>Frontend: Return orderId
    Frontend->>Backend: POST /api/payment-gateway/initiate
    Backend->>PayU: Initialize PayU Payment Form Request
    PayU-->>Backend: Generate Payment Parameters
    Backend-->>Frontend: Return PayU HTML Auto-Submit Form
    Frontend->>PayU: Auto-submit form & redirect Customer
    PayU->>Customer: Present Payment Screen
    Customer->>PayU: Complete payment (UPI / Card)
    PayU->>Backend: POST callback /api/payment-gateway/redirect (success)
    Backend->>DB: Update order status to PAID
    Backend->>DB: Query delivery partners with push subscription
    DB-->>Backend: Return subscriptions
    loop For each delivery partner
        Backend->>RiderSW: Trigger Push notification ("New Order available")
    end
    Backend-->>Frontend: Redirect to /receipt?orderId=...&status=success
    Frontend->>Customer: Render Order Confirmation & tracking details
```

</details>

### 2. Order Handover & Delivery OTP Handshake Flow

To prevent theft and assure completion, orders transitions from `PICKED_UP` to `DELIVERED` using a secure 4-digit OTP generated by the server. This OTP is only readable by the customer, who must verbally share it with the delivery partner upon arrival.

![Order Handover & Delivery OTP Handshake Flow](public/images/delivery_flow.png)

<details>
<summary><b>Show Mermaid Source</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer
    actor Rider as Delivery Partner
    participant Frontend as Partner Dashboard
    participant Backend as API Route (/api/orders/status)
    participant DB as MongoDB
    participant CustPage as Customer Receipt Page

    Rider->>Frontend: Click "CONFIRM PICKED UP"
    Frontend->>Backend: PUT /api/orders/status (status: PICKED_UP)
    Backend->>Backend: Generate random 4-digit OTP
    Backend->>DB: Update order status to PICKED_UP & save OTP
    Backend-->>Frontend: Return success
    CustPage->>Backend: Poll /api/orders/[id] (or Refresh Status)
    Backend->>DB: Fetch order details
    DB-->>Backend: Return Order with OTP
    Backend-->>CustPage: Return Order Details (Status: PICKED_UP, OTP: XXXX)
    CustPage->>Customer: Display OTP to Customer
    Rider->>Customer: Arrives & requests OTP
    Customer->>Rider: Provide OTP (XXXX)
    Rider->>Frontend: Enter OTP & click "VERIFY & DELIVER"
    Frontend->>Backend: PUT /api/orders/status (status: DELIVERED, otp: XXXX)
    Backend->>DB: Fetch order
    DB-->>Backend: Return Order Object
    Backend->>Backend: Validate provided OTP matches DB OTP
    alt OTP Matches
        Backend->>DB: Update order status to DELIVERED
        Backend-->>Frontend: Return success (Order Delivered)
        Frontend->>Rider: Show "Delivery Completed"
    else OTP Mismatch
        Backend-->>Frontend: Return 400 (Invalid OTP)
        Frontend->>Rider: Show "Error: Invalid OTP"
    end
```

</details>

---

## 🗄️ Database Schemas

### User Schema (`models/user.js`)
Tracks profile data, phone authentication status, and Web Push credentials for active listeners.
```javascript
{
  _id: String,             // Phone number acts as unique identifier
  name: String,            // User's name
  phone: String,           // Contact phone number
  role: String,            // 'customer' or 'delivery'
  verified: Boolean,       // Admin approval toggle (required for delivery partners)
  subscription: {          // W3C Web Push subscription info
    endpoint: String,      // Push service URL gateway
    expirationTime: Mixed, // Optional subscription expiry
    keys: {
      p256dh: String,      // Public key for message encryption
      auth: String         // Authentication secret key
    }
  }
}
```

### Order Schema (`models/order.js`)
Stores purchase detail records, campus routing spots, real-time status tracking, and fulfillment signatures.
```javascript
{
  userId: String,          // Phone number of ordering customer
  phone: String,           // Customer contact phone number
  name: String,            // Receiver name
  address: Object,         // Address block: { name, address, landmark }
  cart: Array,             // Purchase items: [{ id, name, price, qty, img, rating, category }]
  paymentMethod: String,   // Payment type (e.g. 'UPI', 'CARD')
  subtotal: Number,        // Cart cost total
  deliveryFee: Number,     // On-campus routing fee (default: ₹10)
  total: Number,           // Total amount paid
  status: String,          // 'PLACED' | 'PAID' | 'ACCEPTED' | 'PICKED_UP' | 'DELIVERED'
  deliveryPartner: String, // Phone number of the assigned delivery rider
  college: String,         // Campus code (e.g. 'dtu', 'nsut')
  venue: String,           // Campus eatery spot (e.g. 'canteen', 'bistro')
  otp: String              // Secure verification passcode generated on PICKED_UP
}
```

---

## 🔌 API Endpoints Documentation

### 1. Verification & Signup

#### `POST /api/verify-phone`
Verifies client's passwordless login via `phone.email` protocol payload and initializes database records.
- **Request Body:**
  ```json
  { "user_json_url": "https://user.phone.email/..." }
  ```
- **Response (200 Success):**
  ```json
  { "success": true, "phone": "+91XXXXXXXXXX" }
  ```

#### `POST /api/check-verification`
Verifies if a specific phone number has been validated and authorized to access delivery rider dashboards.
- **Request Body:**
  ```json
  { "phone": "+91XXXXXXXXXX" }
  ```
- **Response (200 Success):**
  ```json
  { "verified": true }
  ```

---

### 2. Orders Handling

#### `POST /api/Create`
Creates a brand new delivery invoice in the system.
- **Request Body:**
  ```json
  {
    "userId": "+919876543210",
    "name": "Jane Doe",
    "address": { "name": "Jane Doe", "address": "Room 202, Hostel-3", "landmark": "OAT" },
    "cart": [{ "id": 1, "name": "Aloo Paratha", "price": 40, "qty": 2 }],
    "paymentMethod": "UPI",
    "subtotal": 80,
    "deliveryFee": 10,
    "total": 90,
    "college": "dtu",
    "venue": "canteen"
  }
  ```
- **Response (200 Success):**
  ```json
  { "success": true, "orderId": "65b9..." }
  ```

#### `GET /api/orders/pending`
Retrieves all orders in `PAID` state that are currently waiting for a delivery partner to accept.
- **Response (200 Success):**
  ```json
  { "success": true, "orders": [...] }
  ```

#### `GET /api/orders/accepted`
Fetches a list of active orders assigned to the logged-in rider.
- **Query Parameter:** `?phone=+91XXXXXXXXXX`
- **Response (200 Success):**
  ```json
  { "success": true, "orders": [...] }
  ```

#### `GET /api/orders/[id]`
Gets details of a single order.
- **Response (200 Success):**
  ```json
  { "success": true, "order": { ... } }
  ```

#### `PUT /api/orders/status`
Updates order status. Contains status validation logic and OTP generation logic.
- **Request Body (Accepting Order):**
  ```json
  { "orderId": "65b9...", "status": "ACCEPTED", "deliveryPartner": "+91XXXXXXXXXX" }
  ```
- **Request Body (Confirming Pickup):**
  *Automatically generates and stores a 4-digit OTP in the order.*
  ```json
  { "orderId": "65b9...", "status": "PICKED_UP" }
  ```
- **Request Body (Marking Delivered):**
  *Validates the provided OTP. Mismatch returns `400` status code with "Invalid OTP" message.*
  ```json
  { "orderId": "65b9...", "status": "DELIVERED", "otp": "4892" }
  ```
- **Response (200 Success):**
  ```json
  { "success": true, "order": { ... } }
  ```

---

### 3. Payment Gateway

#### `POST /api/payment-gateway/initiate`
Signs order details and constructs auto-submitting form configurations payload for the PayU gateway.
- **Request Body:**
  ```json
  {
    "orderId": "65b9...",
    "amount": 90,
    "firstName": "Jane",
    "email": "test@gmail.com",
    "phone": "9876543210",
    "address": "Room 202, Hostel-3, OAT",
    "pg": "UPI"
  }
  ```
- **Response (200 Success):**
  ```json
  { "success": true, "form": "<form action='https://sandboxsecure.payu.in/...'>..." }
  ```

#### `POST /api/payment-gateway/redirect`
PayU callback destination point. Parses verification responses, changes order status to `PAID`, and coordinates push updates.
- **Payload:** Form UrlEncoded PayU post details (`status`, `txnid`, `firstname`, `amount`).
- **Response:** Redirects (`303`) customer to `/receipt?orderId={txnid}&status={status}`.

---

### 4. Web Push Notifications

#### `POST /api/web-push/subscription`
Registers/updates the active user's Web Push credentials.
- **Request Body:**
  ```json
  {
    "phone": "+91XXXXXXXXXX",
    "subscription": {
      "endpoint": "https://fcm.googleapis.com/fcm/send/...",
      "keys": { "p256dh": "...", "auth": "..." }
    }
  }
  ```
- **Response (200 Success):**
  ```json
  { "message": "Subscription set." }
  ```

#### `POST /api/delivery-person/earnings`
Calculates total accumulated delivery fee earnings for a verified partner.
- **Request Body:**
  ```json
  { "phone": "+91XXXXXXXXXX" }
  ```
- **Response (200 Success):**
  ```json
  { "success": true, "message": "Total earnings", "totalEarnings": 340 }
  ```

---

## 🛠️ Installation & Setup

Follow these steps to run Campus Delivery in your local development environment:

### Prerequisites
- Node.js (v18.x or later)
- MongoDB instance (Atlas or local)
- PayU Developer Account (Keys and Salt for testing sandbox)

### 1. Clone the Project & Install Dependencies
```bash
git clone <repository-url>
cd Campus-Delivery-main
npm install
```

### 2. Generate VAPID Keys
To configure your real-time notification service, generate your public/private VAPID key pairs:
```bash
node generateVapidKeys.js
```
This utility will output two keys (Public and Private). Record these to use in your environment configuration.

### 3. Environment Variables Settings
Create a `.env.local` file in the root of the project with the following configurations:
```env
# MongoDB Connection String
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/campus-delivery

# PayU Credentials
PAYU_KEY=your_payu_merchant_key
PAYU_SALT=your_payu_salt

# App Domains Configuration
NEXT_PUBLIC_DOMAIN=http://localhost:3000
DELIVERY_PAGE=http://localhost:3000/delivery-home

# Web Push Notification VAPID Keys
NEXT_PUBLIC_VAPID_PUBLIC_KEY=your_generated_public_vapid_key
VAPID_PRIVATE_KEY=your_generated_private_vapid_key
```

### 4. Run the Application
Start the Next.js development server:
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser to inspect the application.
