# 🚀 VehicleAid - Setup & Running Guide

## Quick Start

### Option 1: Manual Setup

#### Step 1: Backend Setup
```bash
cd server
npm install
```

Create `.env` file in `server/` directory:
```env
MONGODB_URI=mongodb://localhost:27017/vehicle_breakdown
JWT_SECRET=your_jwt_secret_key
PORT=3000
NODE_ENV=development
```

Start backend:
```bash
npm start          # Production
npm run dev        # Development (requires nodemon)
```

#### Step 2: Frontend Setup
```bash
cd client
npm install
```

Create `.env` file in `client/` directory:
```env
VITE_APP_API_URL=http://localhost:3000/api
```

Start frontend:
```bash
npm run dev
```

### Option 2: One-Command Setup (if concurrently installed)

```bash
npm install-all    # Install all dependencies
npm dev           # Run both server and client
```

---

## 📋 MongoDB Setup

### Local MongoDB
1. Download MongoDB from https://www.mongodb.com/try/download/community
2. Install and run MongoDB
3. Default connection: `mongodb://localhost:27017/vehicle_breakdown`

### MongoDB Atlas (Cloud)
1. Go to https://www.mongodb.com/cloud/atlas
2. Create cluster
3. Get connection string
4. Update `MONGODB_URI` in `server/.env`

Example: `mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/vehicle_breakdown`

---

## ✅ Verification Checklist

After starting both servers:

### Backend Checks
- [ ] Backend running on `http://localhost:3000`
- [ ] Health check: `http://localhost:3000/health` returns `{ success: true }`
- [ ] MongoDB connected (check console log)

### Frontend Checks
- [ ] Frontend running on `http://localhost:5173`
- [ ] Can access login page
- [ ] Can access registration page

---

## 🧪 Testing Workflow

### 1. Test Registration
```
1. Go to http://localhost:5173/register
2. Fill in: Name, Email, Phone, Password
3. Click Register
4. Check console/database for user creation
```

### 2. Test Login
```
1. Go to http://localhost:5173/login
2. Use registered credentials
3. Token should be stored in localStorage
4. Redirected to Dashboard
```

### 3. Test Service Request
```
1. On Dashboard, click "Request Help"
2. Allow location access
3. Describe issue
4. Set priority
5. Submit request
6. Check database for request creation
```

### 4. Test Real-time Features
```
1. Open two browser tabs (user + mechanic)
2. Create request in one tab
3. Check Socket.io notification in other tab
```

---

## 🐛 Common Issues & Solutions

### Issue: MongoDB Connection Failed
**Solution:**
- Check if MongoDB service is running
- Verify `MONGODB_URI` in `.env`
- Check network connectivity
- For MongoDB Atlas, check IP whitelist

### Issue: CORS Error
**Solution:**
- Backend has CORS enabled for all origins
- Check if frontend URL matches API_URL in `.env`
- Clear browser cache

### Issue: Token Not Saving
**Solution:**
- Check browser localStorage (DevTools > Application > Storage)
- Check if login response includes token
- Verify JWT_SECRET is set

### Issue: Socket.io Not Connecting
**Solution:**
- Check WebSocket support in browser
- Verify Socket.io CORS settings
- Check backend console for connection logs

### Issue: Port Already in Use
**Solution:**
```bash
# Windows: Find process on port 3000
netstat -ano | findstr :3000

# Kill process
taskkill /PID <PID> /F

# Or change PORT in .env
```

---

## 📊 Database Check

### MongoDB Shell Commands
```bash
# Connect to MongoDB
mongosh

# Use database
use vehicle_breakdown

# Check collections
show collections

# View users
db.users.find()

# View mechanics
db.mechanics.find()

# View requests
db.requests.find()

# Count documents
db.requests.countDocuments()
```

---

## 🔌 API Testing with cURL

### Register
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "password": "password123",
    "phone": "1234567890"
  }'
```

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
```

### Get Current User (requires token)
```bash
curl http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

---

## 📱 Testing Features

### Feature: Create Service Request
1. Login as user
2. Click "Request Help"
3. Allow location access
4. Fill issue description
5. Select priority (low/medium/high)
6. Click "Request Help" button
7. Should see success toast notification
8. Redirected to dashboard

### Feature: Mechanic Panel
1. Login as mechanic (or register as mechanic first)
2. Navigate to Mechanic Panel
3. View pending requests
4. Click "Accept Job"
5. Update availability toggle
6. View completed jobs

### Feature: Rating System
1. Complete a service request
2. Prompted to rate mechanic
3. Enter rating (1-5) and comment
4. Mechanic's profile updated with new rating

---

## 🚀 Performance Tips

1. **Optimize MongoDB queries** - Add indexes
2. **Use response caching** - Implement Redis
3. **Compress responses** - Use gzip middleware
4. **Minimize bundle** - Vite already does this
5. **Lazy load routes** - Implement code splitting

---

## 📚 Key File Descriptions

### Backend Files
- `server/index.js` - Main Express server with Socket.io
- `server/models/` - Mongoose schemas
- `server/controllers/` - Business logic
- `server/routes/` - API endpoints
- `server/middleware/auth.js` - JWT verification

### Frontend Files
- `client/src/App.jsx` - Main app component
- `client/src/pages/` - Page components
- `client/src/services/` - API calls
- `client/src/context/AuthContext.jsx` - Global auth state

---

## 🎯 Next Steps

1. ✅ Start both servers
2. ✅ Test registration and login
3. ✅ Create service requests
4. ✅ Test mechanic acceptance
5. ✅ Test Socket.io notifications
6. ✅ Add payment integration (Stripe)
7. ✅ Deploy to production

---

## 📞 Useful Commands

```bash
# Install all dependencies
npm install

# Frontend only
cd client && npm run dev

# Backend only
cd server && npm run dev

# Production build
npm run build

# Check MongoDB connection
mongodb://localhost:27017/vehicle_breakdown

# Clear node_modules and reinstall
rm -rf node_modules && npm install
```

---

## 🎓 Learning Resources

- Express.js: https://expressjs.com/
- MongoDB: https://docs.mongodb.com/
- React: https://react.dev/
- Socket.io: https://socket.io/docs/
- Tailwind CSS: https://tailwindcss.com/docs/

---

Good luck! 🚀 If you encounter any issues, check the console logs first!
