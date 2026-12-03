# 🚀 CONEXA – Team Finder & Real-World Problem Solving Platform

**CONEXA** is a MERN Stack-based web application designed to connect students with like-minded teammates, hackathons, and real-world problem-solving opportunities. It provides a platform where students can build teams, discover opportunities, collaborate, and develop practical solutions to real-world challenges.

## 🌟 Key Features

### 👨‍🎓 Student Module
- User registration and login.
- Google Authentication and JWT-based authentication.
- Create and manage student profiles.
- Find teammates based on skills and interests.
- Explore real-world problems posted by approved stakeholders.
- Like, comment, share, and save problem posts.
- Express interest in solving real-world problems.
- Connect with stakeholders.

### 🏢 Stakeholder Module
- Stakeholder registration and organization profiles.
- Admin approval required before accessing posting functionality.
- Create and manage real-world problem statements.
- View student interests and responses.
- Manage posted challenges.

### 🛡️ Admin Module
- Secure admin login.
- View pending stakeholder requests.
- Approve or reject stakeholder registrations.
- Manage stakeholder verification.
- Ensure only approved stakeholders can publish real-world problems.

## 🛠️ Technology Stack

**Frontend:**
- React.js
- Vite
- Tailwind CSS
- Framer Motion
- Lucide React

**Backend:**
- Node.js
- Express.js

**Database:**
- MongoDB Atlas
- Mongoose

**Authentication & Security:**
- JSON Web Token (JWT)
- bcrypt
- Google Authentication
- Protected Routes
- Role-Based Access Control

**Development Tools:**
- Git & GitHub
- Postman
- VS Code

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/VedikaMamidwar/Conexa-team-finder.git
cd Conexa-team-finder
```

### 2. Setup Frontend

```bash
cd client
npm install
npm run dev
```

### 3. Setup Backend

Open another terminal:

```bash
cd server
npm install
npm run dev
```

### 4. Environment Variables

Create a `.env` file inside the server folder.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GOOGLE_CLIENT_ID=your_google_client_id
```

Add any additional environment variables required by your application.

### 5. Access the Application

Frontend: `http://localhost:5173`

Backend: `http://localhost:5000`

API Base URL: `http://localhost:5000/api`

## 🔗 API Modules

| Module | Description |
|---|---|
| Authentication | Register, login, Google login |
| Profile | Create and update student profiles |
| Problems | Create and manage problem posts |
| Problem Interactions | Like, comment, save and share |
| Admin | Stakeholder approval and rejection |

## 🔐 Security & Authorization

- Password hashing using bcrypt.
- JWT-based user authentication.
- Protected API routes.
- Role-based authorization for students, stakeholders, and admins.
- Only admin-approved stakeholders can create real-world problem posts.

## 🎯 Project Objective

The main objective of CONEXA is to bridge the gap between students, teamwork, and real-world challenges by providing a collaborative platform that encourages innovation, skill development, and practical problem-solving.

## 🚀 Future Scope

- AI-based teammate recommendations.
- Advanced skill-based team matching.
- Real-time chat and notifications.
- More hackathon and event integrations.
- Advanced collaboration and project tracking features.

## 👩‍💻 Developed By

**Vedika Mamidwar**

GitHub: [VedikaMamidwar](https://github.com/VedikaMamidwar)

LinkedIn: [Vedika Mamidwar](https://www.linkedin.com/in/vedika-mamidwar-549884293/)

---

⭐ If you find CONEXA interesting, don't forget to star the repository!
