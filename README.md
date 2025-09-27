# Local Passport Authentication Service

> Node.js authentication system using Passport Local Strategy with Express & MongoDB

## 🚀 Quick Start

```bash
npm install
node app.js
# Server: http://localhost:3000
```

## 📡 API Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/auth/register` | User registration | ❌ |
| POST | `/auth/login` | User login | ❌ |
| GET | `/auth/profile` | Get profile | ✅ |
| GET | `/auth/logout` | User logout | ✅ |

## 🧪 API Testing

### 1. User Registration

**✅ Successful Registration**
```json
POST /auth/register
{
  "username": "admin",
  "password": "123456"
}
```

**Registration Success - User Created**
![Registration Success](img/1.png)

**❌ Registration Error - Duplicate User**
![Registration Error](img/2.png)

### 2. User Login

**✅ Successful Login**
```json
POST /auth/login
{
  "username": "admin", 
  "password": "123456"
}
```

**Login Success - Session Created**
![Login Success](img/3.png)

**❌ Login Error - Invalid Credentials**
![Login Error](img/4.png)

### 3. Profile Access (Protected Route)

**✅ Authorized Access**
```
GET /auth/profile
```

**Profile Access - Authenticated User**
![Profile Success](img/7.png)

**❌ Unauthorized Access - No Session**
![Unauthorized Access](img/6.png)

### 4. User Logout

**✅ Successful Logout**
```
GET /auth/logout
```

**Logout Success - Session Destroyed**
![Logout Success](img/5.png)

## 🔧 Tech Stack

- **Express.js** - Web framework
- **Passport.js** - Authentication middleware  
- **MongoDB** - Database with Mongoose
- **bcryptjs** - Password hashing
- **express-session** - Session management


**All endpoints tested successfully! 🎉**