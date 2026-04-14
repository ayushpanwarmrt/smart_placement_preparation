# Smart Placement Preparation Portal - Project Plan

## 1. Project Overview
A web-based platform for students to practice aptitude, logical, and technical quizzes. Includes an AI-driven weak-area analysis powered by Python.

## 2. Tech Stack
- **Frontend:** Pure HTML/CSS (No frameworks).
- **Backend:** Node.js with Express.
- **Database:** MySQL.
- **AI/Analysis:** Python (Performance evaluation script).

## 3. Database Schema (MySQL)
### Users Table
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password VARCHAR(255)
);
```
### Questions Table
```sql
CREATE TABLE questions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    category ENUM('Aptitude', 'Logical Reasoning', 'Technical'),
    question TEXT,
    options JSON, -- Store as JSON array ["A", "B", "C", "D"]
    correct_answer VARCHAR(255)
);
```
### Results Table
```sql
CREATE TABLE results (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    score INT,
    category VARCHAR(50),
    date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## 4. Key Modules & Features
- **Auth:** JWT or Session-based login.
- **Dashboard:** Stats overview + Python-generated suggestions.
- **Quiz:** Real-time timer, dynamic question loading, auto-grading.
- **Python Integration:** Node.js calls `python analysis.py <user_id>` via `child_process`.

## 5. UI Roadmap
- **Screen 1: Landing/Login** - Clean entry point.
- **Screen 2: Dashboard** - The "Heart" of the app.
- **Screen 3: Quiz Interface** - Focus mode with timer.
- **Screen 4: Leaderboard** - Social proof and motivation.
- **Screen 5: Admin Panel** - CRUD for questions.