# ⚡ Smart Home Energy Management System (SHEMS)

A full-stack web application designed to monitor, manage, and optimize household energy consumption. This system enables device-level tracking, real-time energy calculation, cost estimation, and personalized energy-saving recommendations.

---

## 🚀 Features

### 🔐 Authentication & Role Management
- JWT-based authentication with OTP verification
- Role-based access control (Homeowner / Technician)
- Password encryption using BCrypt
- Secure session management with sessionStorage
- Protected API endpoints

### 🏠 Smart Device Management
- Add / Edit / Delete devices
- Device power rating management
- Room-based organization
- Real-time energy consumption calculation
- Usage hour tracking per device

### 📊 Energy Tracking & Analytics
- Real-time energy consumption monitoring
- Monthly consumption reports (kWh)
- Cost estimation (₹ per kWh)
- Device-level energy breakdown
- Savings calculation (30% average)

### 🎨 Modern UI/UX
- Responsive design (mobile, tablet, desktop)
- Collapsible sidebar navigation
- Light/Dark theme toggle
- Real-time calculation preview
- Interactive dashboard with statistics

---

## 🛠️ Tech Stack

### Frontend
- **React 18** with TypeScript
- **Tailwind CSS** for styling
- **React Router DOM** for navigation
- **Axios** for API calls
- **Lucide React** for icons
- **Vite** as build tool

### Backend
- **Spring Boot 3.x**
- **Spring Security** with JWT
- **Spring Data JPA** with Hibernate
- **MySQL 8.x** database
- **Java Mail Sender** for OTP
- **BCrypt** for password hashing

---

# 📂 Project Structure

SmartHomeEnergyManagementSystem/
│
├── backend/     → Spring Boot Application  
└── frontend/    → React Application  

---
---

## 🔧 Installation & Setup

### Prerequisites
- **Node.js** 18+ and npm
- **Java** 17+ (JDK)
- **MySQL** 8.0+
- **Git**
- **IDE**: VS Code (Frontend) & IntelliJ IDEA / Eclipse (Backend)

---

## 🗄️ Backend Setup

### 1️⃣ Clone Repository
```bash
git clone https://github.com/yourusername/smart-home-energy-management-system.git
cd smart-home-energy-management-system/backend
```

### 2️⃣ Create MySQL Database
Open MySQL and run:
```sql
CREATE DATABASE shems_db;
```

### 3️⃣ Configure `application.properties`
Navigate to:
```
backend/src/main/resources/application.properties
```

Add the following configuration:
```properties
# ===============================
# APPLICATION
# ===============================
spring.application.name=shems
server.port=8080

# ===============================
# DATABASE CONFIGURATION
# ===============================
spring.datasource.url=jdbc:mysql://localhost:3306/shems_db
spring.datasource.username=root
spring.datasource.password=your_mysql_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# ===============================
# JPA / HIBERNATE
# ===============================
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

# ===============================
# JWT CONFIGURATION
# ===============================
jwt.secret=yourSecretKeyHereMustBeLongEnoughForHS256Algorithm
jwt.expiration=86400000

# ===============================
# EMAIL CONFIGURATION (Gmail)
# ===============================
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your_email@gmail.com
spring.mail.password=your_16_digit_app_password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
spring.mail.properties.mail.smtp.starttls.required=true
spring.mail.properties.mail.smtp.ssl.trust=smtp.gmail.com
```

### 4️⃣ Gmail App Password Setup
1. Go to [Google Account Security](https://myaccount.google.com/security)
2. Enable **2-Step Verification**
3. Go to **App Passwords**
4. Generate a password for "Mail"
5. Copy the 16-digit password
6. Use it in `spring.mail.password`

⚠️ **IMPORTANT**: Never use your actual Gmail password!

### 5️⃣ Update JWT Secret
Replace `jwt.secret` with a strong random string (min 32 characters):
```bash
# Generate a secure random string:
openssl rand -base64 32
```

### 6️⃣ Run Backend
```bash
# Using Maven
./mvnw spring-boot:run

# Or using IDE
Right-click ShemsApplication.java → Run As → Java Application
```

✅ Backend will start at: **http://localhost:8080**

---

## 🎨 Frontend Setup

### 1️⃣ Navigate to Frontend Directory
```bash
cd ../frontend
```

### 2️⃣ Install Dependencies
```bash
npm install
```

### 3️⃣ Create `.env` File
Create a file named `.env` in the `frontend` folder:
```env
VITE_API_URL=http://localhost:8080
```

### 4️⃣ Start Development Server
```bash
npm run dev
```

✅ Frontend will start at: **http://localhost:5173**

---

## 🔌 API Endpoints

### Authentication
```
POST   /api/auth/register          - User registration
POST   /api/auth/login             - Login (Step 1: sends OTP)
POST   /api/auth/verify-otp        - Login (Step 2: verify OTP & get JWT)
```

### Device Management (Protected)
```
GET    /api/devices                - Get all user devices
POST   /api/devices                - Add new device
PUT    /api/devices/{id}           - Update device
DELETE /api/devices/{id}           - Delete device
```

**Authorization Header Required:**
```
Authorization: Bearer <JWT_TOKEN>
```

---

## 📊 Energy Calculation Formula
```javascript
// Monthly Energy Consumption (kWh)
monthlyKwh = (powerRating × usageHours × 30) / 1000

// Monthly Cost (₹)
monthlyCost = monthlyKwh × 6  // ₹6 per kWh

// Yearly Projection
yearlyKwh = monthlyKwh × 12
yearlyCost = monthlyCost × 12
```

---

## 🎯 Default Credentials

After running the backend, you can register a new account or use test credentials if seeded:

**Homeowner:**
- Email: `homeowner@test.com`
- Password: `Test@123`

**Technician:**
- Email: `technician@test.com`
- Password: `Test@123`

---

## 📸 Screenshots

### 🔐 Login Page
![Login Page](https://github.com/user-attachments/assets/a124f542-d4d0-4f25-976d-33184627e84d)

### 🏠 Dashboard Home
![Dashboard](https://github.com/user-attachments/assets/665dfd71-91ec-4cf0-84f6-530a67912326)

### 📊 Device Management
![Device Management](https://github.com/user-attachments/assets/d0b7d53b-2d8d-4289-a082-eab8bc46b3d6)

### ⚙️ Add Device with Real-time Calculation
![Add Device](https://github.com/user-attachments/assets/c961b1e7-84d4-40c6-813a-d8c6f6667a95)

### 📈 Energy Tracking Dashboard
![Energy Tracking](https://github.com/user-attachments/assets/ecf913d3-fe55-4757-9201-3179d8dfca74)

---
