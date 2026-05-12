# 🏗️ ARCHITECTURE DOCUMENTATION

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
│                     (React + Vite + Tailwind)                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────┬──────────┬──────────┬──────────────────────────┐  │
│  │  Login   │Register  │Dashboard │ Request Help / mechanic │  │
│  │  Page    │  Page    │  Page    │   Panel Page            │  │
│  └──────────┴──────────┴──────────┴──────────────────────────┘  │
│                          ↓ ↑                                      │
│              ┌───────────────────────┐                           │
│              │   React Router (v6)   │                           │
│              └───────────────────────┘                           │
│                          ↓ ↑                                      │
│    ┌────────────────────────────────────────┐                   │
│    │        Context API (Auth State)        │                   │
│    └────────────────────────────────────────┘                   │
│                          ↓ ↑                                      │
│    ┌────────────────────────────────────────┐                   │
│    │    Axios + Socket.io (API Calls)      │                   │
│    └────────────────────────────────────────┘                   │
│                          ↓ ↑                                      │
└─────────────────────────────────────────────────────────────────┘
                             ↓ ↑
                    HTTPS / WebSocket
                             ↓ ↑
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND LAYER                               │
│                (Express.js + Socket.io)                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Express Middleware Stack                     │  │
│  │  ├─ CORS ├─ Body Parser ├─ Auth ├─ Error Handler      │  │
│  └──────────────────────────────────────────────────────────┘  │
│                           ↓ ↑                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │            Route Handlers (15+ endpoints)               │  │
│  │  ├─ /api/auth/register       ├─ /api/auth/login        │  │
│  │  ├─ /api/request/create      ├─ /api/request/accept    │  │
│  │  ├─ /api/mechanic/profile    ├─ /api/mechanic/all      │  │
│  │  └─ ... (12+ more)                                      │  │
│  └──────────────────────────────────────────────────────────┘  │
│                           ↓ ↑                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │           Controller Layer (Business Logic)              │  │
│  │  ├─ authController ├─ requestController               │  │
│  │  └─ mechanicController                                  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                           ↓ ↑                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Socket.io Event Handler                     │  │
│  │  ├─ userConnect ├─ newRequest ├─ updateLocation       │  │
│  │  └─ requestStatus                                       │  │
│  └──────────────────────────────────────────────────────────┘  │
│                           ↓ ↑                                    │
└─────────────────────────────────────────────────────────────────┘
                             ↓ ↑
                    Mongoose ODM Layer
                             ↓ ↑
┌─────────────────────────────────────────────────────────────────┐
│                      DATABASE LAYER                              │
│                   (MongoDB + Schemas)                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              MongoDB Collections                         │  │
│  │  ├─ users          ├─ mechanics        ├─ requests      │  │
│  │  └─ (Geospatial Indexes, Relationships)                │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Data Flow Diagram

```
User Creates Request
    ↓
Frontend collects location + issue
    ↓
POST /api/request/create (via Axios)
    ↓
Backend validates input
    ↓
Creates Request document in MongoDB
    ↓
Socket.io broadcasts to all mechanics
    ↓
🔔 Mechanics receive notification
    ↓
Mechanic clicks "Accept Job"
    ↓
POST /api/request/accept (mechanicId attached)
    ↓
Request status updated to "accepted"
    ↓
Socket.io notifies user
    ↓
User sees mechanic assigned
    ↓
Service completed
    ↓
Mechanic marks as complete
    ↓
POST /api/request/complete (with rating)
    ↓
Mechanic rating updated in DB
    ↓
Request marked as completed
    ↓
Visible in user's service history
```

---

## Authentication Flow

```
┌─────────────────────────────────────────────────┐
│ User Enters Email & Password                    │
│ Clicks Login                                    │
└─────────────────────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────┐
│ Frontend: authService.login(email, password)   │
│ POST /api/auth/login (Axios)                    │
└─────────────────────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────┐
│ Backend: Receives request                       │
│ Finds user in DB                                │
│ Compares password with bcryptjs.compare()       │
└─────────────────────────────────────────────────┘
                   ↓
            ┌──────┴──────┐
            ↓             ↓
       ✅ Valid       ❌ Invalid
            ↓             ↓
      Generate JWT   Return error
            ↓             ↓
      Return token   to frontend
            ↓             ↓
   Store in        Show error
   localStorage    toast
            ↓             ↓
      Redirect      Stay on login
      to dashboard   page
```

---

## Component Hierarchy

```
App
├── AuthProvider (Context)
├── Navbar
│   ├── Logo
│   ├── Nav Links
│   └── User Menu
│
├── Routes
│   ├── /login → Login Page
│   │   ├── Email Input
│   │   └── Password Input
│   │
│   ├── /register → Register Page
│   │   ├── Name Input
│   │   ├── Email Input
│   │   ├── Phone Input
│   │   └── Password Input
│   │
│   ├── /dashboard → Dashboard Page
│   │   ├── Welcome Card
│   │   ├── Stats Cards
│   │   └── Requests Table
│   │
│   ├── /request-help → Request Help Page
│   │   ├── LocationMap Component
│   │   ├── Issue Textarea
│   │   ├── Priority Selector
│   │   └── Submit Button
│   │
│   └── /mechanic-panel → Mechanic Panel Page
│       ├── Availability Toggle
│       ├── Stats Cards
│       ├── Requests List
│       └── Action Buttons
│
└── ToastContainer
```

---

## API Request/Response Examples

### POST /api/auth/register

**Request:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "phone": "9876543210",
  "role": "user"
}
```

**Response (Success):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "9876543210",
    "role": "user"
  }
}
```

---

### POST /api/request/create

**Request:**
```json
{
  "location": {
    "latitude": 28.6139,
    "longitude": 77.2090,
    "address": "Delhi, India"
  },
  "issue": "Engine not starting",
  "priority": "high"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Service request created successfully",
  "request": {
    "_id": "507f1f77bcf86cd799439012",
    "userId": "507f1f77bcf86cd799439011",
    "location": {
      "type": "Point",
      "coordinates": [77.2090, 28.6139],
      "address": "Delhi, India"
    },
    "issue": "Engine not starting",
    "status": "pending",
    "priority": "high",
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

---

## Error Handling Flow

```
Request comes to server
    ↓
Try to process
    ├─ Validation Error
    │   └─ Return 400 { success: false }
    │
    ├─ Authentication Error
    │   └─ Return 401 { success: false }
    │
    ├─ Authorization Error
    │   └─ Return 403 { success: false }
    │
    ├─ Not Found Error
    │   └─ Return 404 { success: false }
    │
    └─ Server Error
        └─ Return 500 { success: false }

Frontend receives error
    ↓
Check response.success
    ├─ If false
    │   └─ Display error toast
    │
    └─ If true
        └─ Process data
```

---

## Socket.io Event Flow

```
Client connects → socket.id generated
    ↓
Emit "userConnect" with userId
    ↓
Server stores: connectedUsers[userId] = socket.id
    ↓
User creates request
    ↓
Emit "newRequest" event with details
    ↓
Server broadcasts to all mechanics
    ↓
Mechanics receive "requestNotification"
    ↓
Mechanic updates location
    ↓
Emit "updateLocation" event
    ↓
Server broadcasts "mechanicLocationUpdate" to user
    ↓
Mechanic accepts job
    ↓
Emit "requestStatus" event
    ↓
Server sends "statusUpdate" to user
    ↓
User sees status change in real-time
```

---

## Database Indexing Strategy

```
Users Collection
├─ email (unique index)
├─ location (2dsphere index)
└─ role (regular index)

Mechanics Collection
├─ userId (indexed)
├─ email (unique index)
├─ location.coordinates (2dsphere index)
├─ availability.isAvailable (indexed)
└─ rating (indexed for sorting)

Requests Collection
├─ userId (indexed)
├─ mechanicId (indexed)
├─ location.coordinates (2dsphere index)
├─ status (indexed for filtering)
├─ userId + status (compound index)
└─ mechanicId + status (compound index)
```

---

## Security Stack

```
Password Security
└─ bcryptjs (salt rounds: 10)

Token Security
├─ JWT with secret key
├─ Expiration: 24 hours
└─ Verified on each request

Request Security
├─ CORS enabled
├─ Rate limiting (optional)
└─ Input validation

Database Security
├─ MongoDB authentication
├─ Connection pooling
└─ Query parameterization via Mongoose
```

---

## Scalability Considerations

```
Current Setup (Single Server)
├─ Single backend instance
├─ Single database
└─ File storage (local/S3)

Scalable Setup
├─ Load balancer
├─ Multiple backend instances
├─ Database replication
├─ Redis cache
├─ CDN for static files
├─ Message queue (Bull/Kafka)
└─ Microservices (Future)
```

---

## Performance Optimization Points

1. **Database**
   - Indexes on frequently queried fields
   - Connection pooling
   - Query optimization

2. **Frontend**
   - Code splitting via Vite
   - Lazy loading components
   - Image optimization
   - CSS bundling

3. **Backend**
   - Response compression
   - Caching strategies
   - Async operations
   - Connection pooling

4. **Network**
   - HTTP/2 support
   - GZIP compression
   - CDN for static assets
   - WebSocket for real-time

---

## Deployment Architecture (Optional)

```
Frontend Deployment
├─ Vercel / Netlify
├─ Built with Vite
├─ Environment variables
└─ Auto-deploy on push

Backend Deployment
├─ Heroku / Railway / AWS
├─ Environment variables
├─ Database URL pointing to Atlas
└─ Auto-deploy on push

Database
├─ MongoDB Atlas
├─ Backups enabled
├─ Network access configured
└─ Monitoring enabled
```

---

This architecture is designed to be:
- ✅ Scalable
- ✅ Maintainable
- ✅ Secure
- ✅ Performant
- ✅ Production-ready
