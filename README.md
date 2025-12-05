# BodaMatrix

A cooperative management system for bodaboda groups. It helps teams manage members, payments, savings, loans, and daily operations from one place.
________________________________________
Features
•	Member registration and profiles
•	Contribution tracking
•	Loan requests and approvals
•	Daily collections
•	Payment history
•	Reports for leaders and members
•	Secure login for admins, riders, and accountants
________________________________________
Tech Stack
•	Backend: Node.js or Python 
•	Database: MySQL
•	Frontend: Flutter or React
________________________________________
Project Structure
bodamatrix/
  backend/
    controllers/
    routes/
    models/
    config/
  frontend/
    lib/
    assets/
    screens/
  docs/
  README.md
________________________________________
Setup Instructions
1. Clone the project
git clone https://github.com/yourusername/bodamatrix.git
cd bodamatrix
2. Install backend dependencies
If using Node.js:
cd backend
npm install
If using Python:
cd backend
pip install -r requirements.txt
________________________________________
Database Setup
1. Create the database
CREATE DATABASE bodamatrix_db;
2. Import the schema (if provided)
mysql -u root -p bodamatrix_db < schema.sql
3. Configure database connection
Update backend/config/db.js (Node.js) or .env file:
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=bodamatrix_db
________________________________________
Running the Backend
Node.js
npm run dev
Python
python app.py
Backend starts on:
http://localhost:3000
________________________________________
Running the Frontend (Flutter)
flutter pub get
flutter run
________________________________________
API Overview
•	POST /api/auth/login
•	POST /api/members
•	GET /api/members/:id
•	POST /api/contributions
•	GET /api/loans
•	POST /api/loans/request
More endpoints will be added in the docs folder.
________________________________________
User Roles
•	Admin: Full access
•	Accountant: Payments, loans, reports
•	Rider: Profile, contributions, loans
________________________________________
Roadmap
•	Add mobile money integration
•	Add GPS tracking for riders
•	Add dashboard analytics
•	Add cooperative voting module
________________________________________
License
Open for modification and community use.

