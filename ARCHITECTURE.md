# Architecture

Surplus Food Solution is a **marketplace mobile app** for sharing, donating, and buying
near-expiry food cheaply. It is a classic three-tier system:

| Tier | Technology | Responsibility |
|------|------------|----------------|
| **Client** | React Native + Expo (SDK 41) | UI, navigation, local auth token & image cache |
| **API** | Node.js + Express | REST endpoints, JWT auth, image processing, validation |
| **Data** | In-memory JavaScript arrays | Users, listings, messages (non-persistent) |

> **Note:** The backend "stores" are plain in-memory arrays (`backend/store/*.js`), so all
> data resets when the server restarts. There is no database. Images are the only thing
> written to disk (`backend/public/assets`).

---

## 1. High-level component diagram

```mermaid
graph TB
    subgraph Client["📱 Mobile App — React Native / Expo"]
        direction TB
        UI["Screens & Components<br/>(10 screens, reusable UI kit)"]
        NAV["Navigation<br/>React Navigation"]
        HOOKS["Hooks<br/>useApi · useAuth · useLocation · useNotifications"]
        AUTHCTX["AuthContext<br/>(global user state)"]
        APILAYER["API layer<br/>apisauce client + endpoint modules"]
        SECURE["expo-secure-store<br/>(JWT token)"]
        CACHE["AsyncStorage cache<br/>(GET responses, 5-min TTL)"]
    end

    subgraph Backend["🖥️ Express REST API — :9000/api"]
        direction TB
        MW["Middleware<br/>helmet · compression · auth (JWT) · validation (Joi) · multer · imageResize (sharp)"]
        ROUTES["Route handlers<br/>/auth /users /listings /listing /categories /messages /my /expoPushTokens"]
        STORES["In-memory stores<br/>users · listings · messages · categories"]
        DISK["Static files<br/>public/assets/*.jpg"]
    end

    EXPO["Expo Push<br/>Notification Service"]

    UI --> NAV
    NAV --> HOOKS
    HOOKS --> AUTHCTX
    HOOKS --> APILAYER
    AUTHCTX --> SECURE
    APILAYER --> SECURE
    APILAYER --> CACHE
    APILAYER -- "HTTP + x-auth-token" --> MW
    MW --> ROUTES
    ROUTES --> STORES
    ROUTES --> DISK
    ROUTES -- "send push" --> EXPO
    EXPO -- "deliver notification" --> UI
```

---

## 2. Request lifecycle (how a call flows end-to-end)

Every request from the app goes through the same client-side pipeline before hitting the
Express middleware chain.

```mermaid
sequenceDiagram
    participant S as Screen
    participant H as useApi hook
    participant C as apisauce client
    participant SS as SecureStore
    participant CA as AsyncStorage cache
    participant API as Express API
    participant MW as Middleware chain
    participant ST as In-memory store

    S->>H: request(args)
    H->>C: apiFunc(args)
    C->>SS: getToken()
    SS-->>C: JWT
    Note over C: addAsyncRequestTransform<br/>attaches x-auth-token header
    C->>API: HTTP request

    alt GET request
        API->>MW: helmet → compression → (auth?) → handler
        MW->>ST: read
        ST-->>API: data
        API-->>C: 200 OK
        C->>CA: cache.store(url, data)
    else GET failed (offline / error)
        C->>CA: cache.get(url)
        CA-->>C: cached data (if < 5 min old)
    end

    C-->>H: response
    H-->>S: { data, error, loading }
```

---

## 3. Authentication & authorization flow

The client holds a JWT in secure storage and attaches it to every request; the backend
verifies it with the shared secret. `useAuth` decodes the token client-side to derive the
current user for `AuthContext`, which in turn decides whether the app shows the
authenticated tab navigator or the auth stack.

```mermaid
graph LR
    subgraph AppRoot["App.js"]
        RESTORE["restoreUser()<br/>reads token on launch"]
        CTX{"AuthContext<br/>user set?"}
        CTX -- "yes" --> APPNAV["AppNavigator<br/>(bottom tabs)"]
        CTX -- "no" --> AUTHNAV["AuthNavigator<br/>(Welcome/Login/Register)"]
    end

    LOGIN["LoginScreen"] -->|"POST /api/auth"| AUTHR["auth route<br/>validate + match password"]
    AUTHR -->|"jwt.sign(userId,name,email)"| TOKEN["JWT token"]
    TOKEN --> USEAUTH["useAuth.logIn()<br/>jwtDecode + store"]
    USEAUTH --> SECURE["expo-secure-store"]
    USEAUTH --> CTX
    RESTORE --> SECURE

    PROTECTED["Protected routes<br/>/messages /my/listings"] --> AUTHMW["auth middleware<br/>jwt.verify(x-auth-token)"]
    AUTHMW -->|"valid"| HANDLER["handler sets req.user"]
    AUTHMW -->|"missing / invalid"| DENY["401 / 400"]
```

> ⚠️ **Security notes (present in the code as-is):**
> - The JWT secret is a hard-coded literal (`"jwtPrivateKey"`) in both `routes/auth.js` and
>   `middleware/auth.js`.
> - `auth` middleware is **commented out** on `POST /api/listings`, so listing creation is
>   currently unauthenticated (`req.user` may be undefined).
> - Passwords are stored and compared in **plain text** in the users store.
>
> These are called out for accuracy, not endorsed — they are candidates for hardening.

---

## 4. Feature flow — creating a listing (upload)

This is the most involved path: multipart upload, server-side image resizing into two
sizes, and validation ordering that matters.

```mermaid
sequenceDiagram
    participant U as UploadScreen (Formik)
    participant L as api/listings.addListing
    participant API as POST /api/listings
    participant M as multer
    participant V as validateWith(Joi) + validateCategoryId
    participant IR as imageResize (sharp)
    participant ST as listings store

    U->>U: pick images + location (useLocation)
    U->>L: addListing(listing, onUploadProgress)
    Note over L: builds FormData<br/>(title, price, categoryId, description, images[], location)
    L->>API: multipart POST (progress events)
    API->>M: upload.array("images", maxImageCount)
    M->>V: req.body now populated → validate
    V->>IR: valid → resize each image
    Note over IR: writes *_full.jpg (2000px q50)<br/>+ *_thumb.jpg (100px q30)<br/>to public/assets, deletes temp
    IR->>ST: store.addListing(listing)
    ST-->>API: listing (with generated id)
    API-->>U: 201 Created
```

---

## 5. Messaging + push notification flow

```mermaid
sequenceDiagram
    participant B as Buyer (ContactSellerForm)
    participant API as POST /api/messages
    participant LS as listings store
    participant US as users store
    participant MS as messages store
    participant EX as Expo Push Service
    participant SD as Seller device

    B->>API: { listingId, message } (+ x-auth-token)
    API->>API: auth middleware → req.user
    API->>LS: getListing(listingId)
    API->>US: getUserById(listing.userId) → target seller
    API->>MS: add({ from, to, listingId, content })
    alt seller has valid Expo push token
        API->>EX: sendPushNotification(token, message)
        EX->>SD: deliver notification
    end
    API-->>B: 201 Created
```

The device registers its Expo push token on app start via `useNotifications` →
`POST /api/expoPushTokens`, so the backend knows where to deliver.

---

## 6. Navigation map

```mermaid
graph TD
    ROOT["NavigationContainer"] --> DECISION{"AuthContext.user?"}
    DECISION -- "no" --> AUTH["AuthNavigator (Stack)"]
    AUTH --> W["Welcome"]
    AUTH --> LOG["Login"]
    AUTH --> REG["Register"]

    DECISION -- "yes" --> APP["AppNavigator (Bottom Tabs)"]
    APP --> FEED["Feed tab → FeedNavigator (Stack)"]
    FEED --> LISTINGS["Listings"]
    FEED --> DETAILS["ListingDetails"]
    APP --> NEW["＋ New Listing → ListingEdit"]
    APP --> ACC["Account tab → AccountNavigator (Stack)"]
    ACC --> ACCOUNT["Account"]
    ACC --> MESSAGES["Messages"]
```

---

## Directory reference

```
app/                         React Native client
├── api/                     apisauce client + one module per resource
├── auth/                    AuthContext, useAuth, secure-store wrapper
├── components/              reusable UI kit (Button, Card, forms, …)
├── config/                  colors, styles, settings (apiUrl)
├── hooks/                   useApi, useAuth, useLocation, useNotifications
├── navigation/             Auth / App / Feed / Account navigators
├── screens/                10 screens
└── utility/                cache (AsyncStorage TTL), logger

backend/                     Express REST API
├── config/                  default / development / production JSON
├── middleware/              auth, validation, imageResize, delay
├── mappers/                 shape store records into API resources
├── routes/                  one router per resource
├── store/                   in-memory arrays (users, listings, messages, categories)
└── utilities/               Expo push notifications
```
