🏋️‍♂️ Gym Management System - GitHub Wiki
Welcome to the Gym Management System Wiki!
This comprehensive documentation will help you understand, set up, and deploy the Gym Management System - a full-stack application for managing gym operations including members, trainers, classes, and payments.

📚 Table of Contents
Project Overview

Technology Stack

Architecture

Features

Getting Started

Frontend Setup

Backend Setup

Database Configuration

API Documentation

Deployment Guide

Environment Variables

Troubleshooting

Contributing

License

Project Overview
The Gym Management System is a complete solution for fitness centers to manage their daily operations. It provides an intuitive dashboard for staff to manage members, track payments, schedule classes, and monitor trainers - all from a single interface.

Key Highlights
✅ Production-ready full-stack application

✅ Responsive design works on desktop, tablet, and mobile

✅ JWT Authentication for secure access

✅ RESTful API with Swagger documentation

✅ GitHub Pages deployment for frontend

Technology Stack
Frontend
Technology	Version	Purpose
React	19.2.5	UI Framework
Vite	8.0.11	Build tool & dev server
Axios	1.16.0	HTTP client for API calls
CSS3	-	Custom styling with gradients
Backend
Technology	Version	Purpose
.NET 9	9.0	Web API Framework
Entity Framework Core	9.0	ORM for database access
SQL Server	-	Database
JWT Bearer	9.0	Authentication
BCrypt	4.1.0	Password hashing
Swagger	7.3.1	API documentation
Dev Tools
Git & GitHub - Version control

GitHub Pages - Frontend hosting

GitHub Actions - CI/CD pipeline

Architecture
text
┌─────────────────────────────────────────────────────────────┐
│                     Client Browser                          │
│                  (React + Vite App)                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Pages                             │
│              (Static Frontend Hosting)                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ API Calls
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   .NET 9 Web API                            │
│              (Backend - Deployed Separately)                │
└─────────────────────────────────────────────────────────────┘
                              │
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    SQL Server Database                      │
│              (User, Member, Payment, Workout)               │
└─────────────────────────────────────────────────────────────┘
Data Flow
User accesses the React frontend via GitHub Pages

Frontend makes API calls to .NET backend

Backend processes requests and interacts with SQL Server

Data is returned to frontend and displayed to user

Features
🏠 Dashboard
Real-time statistics (Total Members, Active Members, Revenue)

Recent members list

Quick action buttons

👥 Member Management
Add, edit, delete members

Track membership types (Basic/Premium)

View member details and join dates

Member search and filtering

👨‍🏫 Trainer Management
Add/remove trainers

View trainer schedules

Track specialties and experience

📚 Class Management
Create and schedule gym classes

Book members into classes

Track capacity and availability

View enrolled members

💰 Payment Processing
Record member payments

Generate payment receipts

Track payment history

Update payment status

🔐 Authentication
User registration

JWT token-based login

Password encryption with BCrypt

Role-based access control

Getting Started
Prerequisites
Requirement	Version	Download
Node.js	20+	nodejs.org
.NET SDK	9.0+	dotnet.microsoft.com
SQL Server	2019+	microsoft.com
Git	Latest	git-scm.com
Clone the Repository
bash
# Clone backend
git clone https://github.com/yogiinarendranath-cell/UserManagement.API.git
cd UserManagement.API

# Clone frontend
git clone https://github.com/yogiinarendranath-cell/gym-management-frontend.git
cd gym-management-frontend
Frontend Setup
1. Install Dependencies
bash
cd gym-frontend
npm install
2. Configure API URL
Create .env.development:

env
VITE_API_URL=http://localhost:5054/api
Update src/api.js:

javascript
import axios from 'axios'

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:5054/api',
  headers: { 'Content-Type': 'application/json' }
})

export default api
3. Run Development Server
bash
npm run dev
Open http://localhost:5173

4. Build for Production
bash
npm run build
The build output will be in the dist/ folder.

5. Deploy to GitHub Pages
bash
npm run deploy
Backend Setup
1. Restore Dependencies
bash
cd GymManagementSystem
dotnet restore
2. Configure Database Connection
Update appsettings.json:

json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=GYMSystemDB;Trusted_Connection=True;TrustServerCertificate=true"
  },
  "Jwt": {
    "Key": "your-super-secret-key-at-least-32-characters-long",
    "Issuer": "GymManagementSystem",
    "Audience": "GymManagementSystemUsers",
    "ExpiryInMinutes": 1440
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
3. Create Database and Run Migrations
bash
dotnet ef migrations add InitialCreate
dotnet ef database update
4. Run the API
bash
dotnet run
The API will be available at:

HTTP: http://localhost:5053

HTTPS: https://localhost:7262

Swagger: http://localhost:5053/swagger

5. Test the API
Open your browser and navigate to http://localhost:5053/swagger to see all available endpoints.

Database Configuration
Entity Framework Core Models
csharp
// Models/Member.cs
public class Member
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
    public string Phone { get; set; }
    public string Membership { get; set; }  // Basic, Premium
    public string Status { get; set; }       // Active, Inactive
    public DateTime JoinDate { get; set; }
    public ICollection<Payment> Payments { get; set; }
    public ICollection<Attendance> Attendances { get; set; }
}
Database Schema
Table	Description
Members	Member information
Payments	Payment records
Workouts	Available workout classes
MemberWorkouts	Member class bookings
Attendances	Daily attendance tracking
Users	Authentication users
MembershipPlans	Membership plan types
Seeding Sample Data
sql
-- Insert sample membership plans
INSERT INTO MembershipPlans (Name, DurationMonths, Price)
VALUES 
('Basic', 1, 49.00),
('Premium', 1, 99.00),
('Annual', 12, 499.00);

-- Insert sample members
INSERT INTO Members (Name, Email, Phone, Membership, Status, JoinDate)
VALUES 
('John Doe', 'john@example.com', '1234567890', 'Premium', 'Active', GETDATE()),
('Jane Smith', 'jane@example.com', '1234567891', 'Basic', 'Active', GETDATE());
API Documentation
Authentication Endpoints
Method	Endpoint	Description
POST	/api/Auth/register	Register new user
POST	/api/Auth/login	Login and get JWT token
Member Endpoints
Method	Endpoint	Description
GET	/api/Member	Get all members
GET	/api/Member/{id}	Get member by ID
POST	/api/Member	Create new member
PUT	/api/Member/{id}	Update member
DELETE	/api/Member/{id}	Delete member
Payment Endpoints
Method	Endpoint	Description
GET	/api/Payment	Get all payments
POST	/api/Payment	Create payment
GET	/api/Payment/member/{memberId}	Get member payments
Workout Endpoints
Method	Endpoint	Description
GET	/api/Workout	Get all workouts
POST	/api/Workout	Create workout
POST	/api/Workout/assign	Assign workout to member
Attendance Endpoints
Method	Endpoint	Description
POST	/api/Attendance/check-in	Member check-in
POST	/api/Attendance/check-out	Member check-out
GET	/api/Attendance/{memberId}	Get member attendance
Deployment Guide
Deploy Frontend to GitHub Pages
bash
cd gym-frontend

# Install gh-pages
npm install --save-dev gh-pages

# Update package.json
# Add: "homepage": "https://username.github.io/gym-management-frontend"
# Add: "predeploy": "npm run build", "deploy": "gh-pages -d dist"

# Deploy
npm run deploy
Then enable GitHub Pages in repository Settings → Pages → Branch: gh-pages

Deploy Backend to Azure App Service
bash
# Install Azure CLI
# Login to Azure
az login

# Deploy
az webapp up --name gym-management-api --runtime "DOTNET:9.0" --sku FREE
Deploy Backend to Render.com
Create a Dockerfile in the backend root

Push to GitHub

Connect repository to Render

Render will auto-deploy

Environment Configuration
Create .env.production:

env
VITE_API_URL=https://your-backend-url.com/api
Environment Variables
Frontend (.env)
Variable	Description	Example
VITE_API_URL	Backend API URL	http://localhost:5054/api
Backend (appsettings.json)
Variable	Description	Example
ConnectionStrings:DefaultConnection	Database connection	Server=localhost;Database=GYMSystemDB;...
Jwt:Key	JWT signing key	super-secret-key-32-chars
Jwt:Issuer	Token issuer	GymManagementSystem
Jwt:Audience	Token audience	GymManagementSystemUsers
Troubleshooting
Common Issues and Solutions
Issue	Solution
Port already in use	Use different port: dotnet run --urls=http://localhost:5054
CORS errors	Update CORS policy in Program.cs with your frontend URL
Database connection fails	Check connection string and ensure SQL Server is running
Build fails with BOM error	Re-save CSS files with UTF-8 without BOM encoding
GitHub Pages shows 404	Ensure gh-pages branch is selected in Pages settings
API calls fail in production	Update VITE_API_URL to point to live backend
Debugging
Frontend:

bash
# Open browser console (F12) to see errors
# Check Network tab for API call status
Backend:

bash
# Enable detailed logging
dotnet run --verbosity detailed

# Check Swagger for API availability
http://localhost:5053/swagger
Contributing
How to Contribute
Fork the repository

Create a feature branch

Commit your changes

Push to the branch

Open a Pull Request

Coding Standards
Use meaningful variable names

Add comments for complex logic

Write unit tests for new features

Follow existing code formatting

Reporting Issues
Open an issue on GitHub with:

Clear description of the problem

Steps to reproduce

Expected vs actual behavior

Screenshots if applicable

License
This project is licensed under the MIT License - see the LICENSE file for details.

text
MIT License

Copyright (c) 2026 Narendra Nath

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
Support
For questions, issues, or feature requests:

📧 Email: narendra.nath@example.com

🐙 GitHub Issues: Create Issue

💬 LinkedIn: Narendra Nath

Acknowledgments
React Team for the amazing framework

.NET Team for the robust backend platform

Vite for the fast build tool

GitHub for free hosting and CI/CD

🎉 You're Ready!
Congratulations! You now have a complete Gym Management System. Your frontend is live on GitHub Pages, and your backend is ready for deployment.

Live Demo: https://yogiinarendranath-cell.github.io/gym-management-frontend/

Repository: github.com/yogiinarendranath-cell/gym-management-frontend

Built with ❤️ by Narendra Nath

Last Updated: May 2026

