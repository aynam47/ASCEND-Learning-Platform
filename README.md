# ASCEND – Learning Platform

ASCEND is a Python Flask-based learning platform designed to help students explore learning opportunities, connect with mentors, ask questions, and follow personalized learning roadmaps.

## ✨ Features

- Student registration and login
- Student dashboard and profile
- Ask and view questions
- Mentor and student interaction
- Mentorship requests
- Learning roadmaps
- Career exploration
- Alumni section
- Admin dashboard and user management
- Backend API and database support

## 🛠️ Technologies Used

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Python
- Flask
- Flask-SQLAlchemy
- Flask-Migrate
- Flask-Login
- Flask-CORS

### Database
- SQLite
- SQLAlchemy

## 📁 Project Structure

```text
ASCEND/
│
├── ascend-ui/
│   ├── css/
│   ├── js/
│   ├── *.html
│   └── README.md
│
├── backend/
│   ├── migrations/
│   ├── routes/
│   │   ├── api.py
│   │   └── auth.py
│   ├── app.py
│   ├── config.py
│   ├── models.py
│   ├── init_db.py
│   ├── seed_db.py
│   └── requirements.txt
│
├── .gitignore
└── README.md
