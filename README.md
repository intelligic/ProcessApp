📘 Process App – Company Process Management System
🧠 Project Overview

Process App is an internal web application designed to manage and document company processes in a structured and centralized way.

It allows organizations to create, edit, and maintain standard operating procedures (SOPs), workflows, and internal documentation so that employees can easily access and follow them.

🎯 Purpose
Centralize company processes and documentation
Standardize workflows across teams
Reduce dependency on individuals for process knowledge
Improve onboarding and training efficiency
👥 User Roles
🔹 Admin
Create and manage processes
Edit and update documentation
Organize content structure
🔹 Employee
View processes
Follow step-by-step documentation
Use processes for daily work
🏗️ Tech Stack
Frontend: React (Vite)
Backend: Node.js + Express
Database: MongoDB
Authentication: JWT
Editor: CKEditor (Rich Text Editor for process content)
📁 Folder Structure
/client        → Frontend (Vite app)
/server        → Backend API
/routes        → API routes
/controllers   → Business logic
/models        → Database schemas
/middleware    → Auth handling
/config        → DB configuration
⚙️ Setup Instructions
1. Clone Repository
git clone <your-repo-url>
cd process-app
2. Install Dependencies
cd client
npm install

cd ../server
npm install
🔐 Environment Variables

This project requires environment variables for both backend and frontend.

🖥️ Backend (.env inside /server)

Create a .env file in /server:

PORT=5000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
📖 Backend Variables Explanation
PORT → Server running port (default: 5000)
MONGO_URL → MongoDB connection string
JWT_SECRET → Token signing key for authentication
🌐 Frontend (.env inside /client)

Create a .env file in /client:

VITE_API_BASE_URL=http://localhost:5000/api
📖 Frontend Variables Explanation
VITE_API_BASE_URL → Backend API base URL
⚠️ Important Notes
.env files should not be committed to GitHub
Add .env to .gitignore
Use different values for production
📦 Recommended: .env.example
# Backend
PORT=
MONGO_URL=
JWT_SECRET=

# Frontend
VITE_API_BASE_URL=
▶️ Run Application
Start Backend
cd server
npm run dev
Start Frontend
cd client
npm run dev
🔑 Key Features
Create and manage company processes
Rich text documentation using CKEditor
Structured content storage
Role-based access control
Centralized knowledge base
🔄 Core Modules
📌 Process Module
Create process documents
Edit and update workflows
Store structured content
📝 Editor Module (CKEditor)
Rich text editing
Formatting (headings, lists, links, etc.)
Used for writing detailed process documentation
🔐 Authentication Module
Login system
JWT-based authentication
Protected routes
🚀 Deployment
Frontend: Vercel / Netlify
Backend: Render / VPS
Database: MongoDB Atlas
🛠️ Common Issues & Fixes

❌ MongoDB not connecting
✔️ Check MONGO_URL

❌ Auth issues
✔️ Verify JWT_SECRET

❌ API not working
✔️ Check VITE_API_BASE_URL

🔒 Security Notes
Do not expose .env files
Use strong JWT secrets
Restrict unauthorized access to process editing
🤝 Contribution Guide
Create a branch
git checkout -b feature-name
Make changes
Test properly
Push changes
git push origin feature-name
Create Pull Request
📌 Important Notes
Do not delete existing processes without backup
Maintain proper structure while editing content
Ensure processes are clearly documented
📞 Support

Refer to this README for setup and troubleshooting or contact the project maintainer.
