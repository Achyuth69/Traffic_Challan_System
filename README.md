# 🚦 Traffic Challan System

The **Traffic Challan System** is a MERN-based web application designed to help traffic authorities efficiently issue, manage, and track challans. It provides secure authentication, challan management, and payment tracking features for both officers and users.

---

## 🧾 Overview
This system digitalizes the process of issuing and managing traffic challans. It allows authorized personnel to register, log in, and issue challans to vehicle owners. Each challan contains details such as offence type, amount, vehicle number, and payment status.

---

## ✨ Features
- Officer registration and login (JWT authentication)
- Create, view, update, and delete challans
- Search challans by vehicle number or challan ID
- Mark challans as paid/unpaid
- Upload evidence (image, video, etc.)
- Secure API endpoints
- MongoDB database integration

---

## 🛠️ Prerequisites
Before running the app, ensure you have installed:
- Node.js (v16+)
- MongoDB
- npm or yarn

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/yourusername/traffic-challan-system.git
cd traffic-challan-system
```

### 2️⃣ Install dependencies
```bash
npm install
```

### 3️⃣ Create an environment file
Create a `.env` file in the project root and add the following:
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/traffic_challan_db
JWT_SECRET=your_jwt_secret_key
```

### 4️⃣ Start the server
```bash
npm run dev
# or
node server.js
```

Server will start at:  
👉 http://localhost:5000

---

## 🔑 API Endpoints

### 👮 Authentication
| Method | Endpoint | Description |
|---------|-----------|-------------|
| POST | `/api/auth/register` | Register a new officer |
| POST | `/api/auth/login` | Officer login and get JWT token |

### 🚗 Challans
| Method | Endpoint | Description |
|---------|-----------|-------------|
| GET | `/api/challans` | Get all challans |
| GET | `/api/challans/:id` | Get challan by ID |
| POST | `/api/challans` | Create a new challan |
| PUT | `/api/challans/:id` | Update challan details |
| DELETE | `/api/challans/:id` | Delete a challan |
| POST | `/api/challans/:id/pay` | Mark challan as paid |

**Example Challan JSON:**
```json
{
  "vehicleNumber": "KA01AB1234",
  "offence": "Signal Jumping",
  "amount": 500,
  "date": "2025-11-03",
  "issuedBy": "Officer123",
  "status": "unpaid",
  "notes": "Did not stop at red signal"
}
```

---

## 🧩 Models Summary

### User
| Field | Type | Description |
|--------|------|-------------|
| name | String | Officer name |
| email | String | Officer email |
| password | String | Hashed password |
| role | String | 'officer' or 'admin' |

### Challan
| Field | Type | Description |
|--------|------|-------------|
| challanId | String | Auto-generated ID |
| vehicleNumber | String | Vehicle registration number |
| offence | String | Offence type |
| amount | Number | Fine amount |
| status | String | Paid / Unpaid |
| evidence | String | File path or URL |
| issuedBy | ObjectId | Reference to User |
| date | Date | Issue date |

---

## 🧪 Testing
You can test the APIs using Postman:
1. Register a new officer
2. Login and copy the token
3. Use token in `Authorization: Bearer <token>` header
4. Create and manage challans

---

## 🤝 Contributing
Contributions are welcome!  
Steps:
1. Fork the repo  
2. Create a new branch: `git checkout -b feature/new-feature`  
3. Commit changes and push: `git push origin feature/new-feature`  
4. Create a Pull Request

---

## 🪪 License
This project is licensed under the **MIT License**.  
Feel free to use and modify it as needed.

---

## 📞 Contact
**Author:** Achyuth Parisha  
**GitHub:** https://github.com/Achyuth69
