# ⚡ QUICK REFERENCE GUIDE

## 🚀 Get Started in 3 Minutes

### Terminal 1: Backend
```bash
cd server && npm install && npm start
```

### Terminal 2: Frontend  
```bash
cd client && npm install && npm run dev
```

### Terminal 3: MongoDB
```bash
mongosh
```

---

## 🔐 Test Credentials

### Create New User
- Go to: `http://localhost:5173/register`
- Fill form and register

### Or Use Demo
```
Email: demo@example.com
Password: demo123
```

---

## 📱 Main Pages

| Page | URL | Purpose |
|------|-----|---------|
| Login | `/login` | User authentication |
| Register | `/register` | New user signup |
| Dashboard | `/dashboard` | View requests |
| Request Help | `/request-help` | Create new request |
| Mechanic Panel | `/mechanic-panel` | Manage jobs |

---

## 🔌 Key API Calls

### Register
```javascript
POST /api/auth/register
{
  "name": "John",
  "email": "john@example.com",
  "password": "password123",
  "phone": "9876543210"
}
```

### Create Request
```javascript
POST /api/request/create
Headers: {
  "Authorization": "Bearer TOKEN"
}
Body: {
  "location": {
    "latitude": 28.6139,
    "longitude": 77.2090,
    "address": "Delhi"
  },
  "issue": "Engine issue",
  "priority": "high"
}
```

### Find Mechanics
```javascript
GET /api/request/nearby-mechanics?longitude=77.2090&latitude=28.6139&maxDistance=5000
```

---

## 🗂️ File Locations

| Feature | Files |
|---------|-------|
| Auth | `server/controllers/authController.js`, `server/routes/authRoutes.js` |
| Requests | `server/controllers/requestController.js`, `server/routes/requestRoutes.js` |
| Mechanics | `server/controllers/mechanicController.js`, `server/routes/mechanicRoutes.js` |
| Models | `server/models/User.js`, `server/models/Mechanic.js`, `server/models/Request.js` |
| Frontend Auth | `client/src/context/AuthContext.jsx` |
| API Layer | `client/src/services/` |
| Pages | `client/src/pages/` |
| Components | `client/src/components/` |

---

## 🔧 Common Tasks

### Add New API Endpoint
1. Create controller method in `server/controllers/`
2. Add route in `server/routes/`
3. Create service in `client/src/services/`
4. Call from component

### Add New Page
1. Create `Page.jsx` in `client/src/pages/`
2. Add route in `client/src/App.jsx`
3. Add navigation in `client/src/components/Navbar.jsx`

### Debug Backend
```bash
cd server
npm run dev  # Use nodemon for auto-restart
```

### Debug Frontend
```bash
# Open browser DevTools (F12)
# Check Console tab for errors
# Check Application tab for localStorage/tokens
```

---

## 💾 Database Commands

```bash
# Start MongoDB shell
mongosh

# Use database
use vehicle_breakdown

# Check collections
show collections

# View all users
db.users.find().pretty()

# View all mechanics
db.mechanics.find().pretty()

# View all requests
db.requests.find().pretty()

# Count requests
db.requests.countDocuments()

# Find pending requests
db.requests.find({ status: "pending" })

# Delete a user
db.users.deleteOne({ email: "test@example.com" })
```

---

## 🔑 Environment Setup

### Backend (.env)
```env
MONGODB_URI=mongodb://localhost:27017/vehicle_breakdown
JWT_SECRET=mysecretkeychange
PORT=3000
NODE_ENV=development
```

### Frontend (.env)
```env
VITE_APP_API_URL=http://localhost:3000/api
```

---

## 🐛 Quick Fixes

| Issue | Solution |
|-------|----------|
| Port 3000 in use | Kill process: `lsof -i :3000` → `kill -9 PID` |
| MongoDB not found | Start MongoDB: `mongod` or `brew services start mongodb-community` |
| Node modules missing | `npm install` in respective folder |
| Hot reload not working | Restart dev server |
| Token expired | Clear localStorage and login again |

---

## 💡 Code Snippets

### Login User
```javascript
const response = await authService.login(email, password);
localStorage.setItem('token', response.token);
```

### Create Request
```javascript
const response = await requestService.createRequest(
  { latitude, longitude, address },
  issue,
  priority
);
```

### Fetch User Requests
```javascript
const response = await requestService.getUserRequests(status);
console.log(response.requests); // Array of requests
```

### Socket.io Event
```javascript
socket.on('requestNotification', (data) => {
  console.log('New request:', data);
  toast.success('New request available!');
});
```

---

## 📊 Project URLs

| Service | URL |
|---------|-----|
| Frontend | `http://localhost:5173` |
| Backend | `http://localhost:3000` |
| API Health | `http://localhost:3000/health` |
| MongoDB | `mongodb://localhost:27017` |

---

## 🚀 Deployment Checklist

- [ ] Update all environment variables
- [ ] Build frontend: `npm run build`
- [ ] Test production build locally
- [ ] Deploy backend to Heroku/Railway/Vercel
- [ ] Deploy frontend to Vercel/Netlify
- [ ] Update API URLs in frontend
- [ ] Set up MongoDB Atlas
- [ ] Enable HTTPS
- [ ] Configure domain names
- [ ] Set up monitoring

---

## 📞 Support Commands

```bash
# Check Node version
node --version

# Check npm version
npm --version

# Check MongoDB version
mongod --version

# List all npm packages
npm list

# Update npm
npm install -g npm@latest

# Clear npm cache
npm cache clean --force

# Check disk space
df -h
```

---

## ⚠️ Important Notes

1. **Never commit .env files** - Add to .gitignore
2. **Change JWT_SECRET** before production
3. **Use HTTPS** in production
4. **Enable MongoDB authentication**
5. **Set up CORS properly** for your domain
6. **Use environment-specific configs**
7. **Regular database backups**
8. **Monitor error logs**
9. **Set up CI/CD pipeline**
10. **Keep dependencies updated**

---

## 🎯 Quick Wins to Improve Project

1. Add input sanitization (prevent XSS)
2. Implement rate limiting
3. Add email verification
4. Add password reset flow
5. Implement user profiles
6. Add search filters
7. Implement pagination
8. Add loading skeletons
9. Add error boundaries
10. Implement service worker

---

**Happy Developing! 🎉**
