# Smart Placement Preparation Portal - Full Technical Implementation

## 1. Project Structure
```text
/smart-placement-portal
├── /backend
│   ├── /controllers
│   │   ├── authController.js
│   │   ├── quizController.js
│   │   └── userController.js
│   ├── /models
│   │   └── db.js (MySQL connection)
│   ├── /routes
│   │   ├── authRoutes.js
│   │   └── apiRoutes.js
│   └── server.js
├── /frontend (Visualized on Canvas)
│   ├── /css
│   │   └── style.css
│   ├── dashboard.html
│   ├── login.html
│   ├── quiz.html
│   └── leaderboard.html
├── /python
│   └── analysis.py
├── /database
│   └── schema.sql
└── package.json
```

---

## 2. Backend: server.js (Node.js + Express)
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const session = require('express-session');
const { exec } = require('child_process');
const mysql = require('mysql2');
const path = require('path');

const app = express();
app.use(bodyParser.json());
app.use(express.static(path.join(__dirname, '../frontend')));

// MySQL Connection
const db = mysql.createConnection({
    host: 'localhost',
    user: 'root',
    password: 'your_password',
    database: 'placement_portal'
});

db.connect(err => {
    if (err) throw err;
    console.log('MySQL Connected...');
});

// Execute Python Script for AI Analysis
app.get('/api/analysis/:userId', (req, res) => {
    const userId = req.params.userId;
    // Command: python python/analysis.py <userId>
    exec(`python ../python/analysis.py ${userId}`, (error, stdout, stderr) => {
        if (error) {
            console.error(`Error: ${error.message}`);
            return res.status(500).json({ error: 'Analysis failed' });
        }
        try {
            const result = JSON.parse(stdout);
            res.json(result);
        } catch (e) {
            res.json({ message: stdout });
        }
    });
});

app.listen(3000, () => console.log('Server running on http://localhost:3000'));
```

---

## 3. AI Module: python/analysis.py
```python
import sys
import json
import random

def analyze_performance(user_id):
    # In a real project, you would fetch user data from MySQL here
    # For now, let's simulate a basic "Weak Area" detection logic
    categories = ["Aptitude", "Logical Reasoning", "Technical"]
    weak_area = random.choice(categories)
    
    analysis = {
        "user_id": user_id,
        "weak_area": weak_area,
        "suggestion": f"Focus more on {weak_area} practice sets.",
        "readiness_score": random.randint(60, 95)
    }
    
    # Returning data back to Node.js as JSON string
    print(json.dumps(analysis))

if __name__ == "__main__":
    if len(sys.argv) > 1:
        user_id = sys.argv[1]
        analyze_performance(user_id)
```

---

## 4. Database: schema.sql
```sql
CREATE DATABASE IF NOT EXISTS placement_portal;
USE placement_portal;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password VARCHAR(255)
);

CREATE TABLE questions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    category ENUM('Aptitude', 'Logical Reasoning', 'Technical'),
    question TEXT,
    options JSON,
    correct_answer VARCHAR(255)
);

CREATE TABLE results (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    score INT,
    category VARCHAR(50),
    date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Sample Data
INSERT INTO questions (category, question, options, correct_answer) VALUES 
('Aptitude', 'What is 15% of 200?', '["20", "25", "30", "35"]', '30'),
('Technical', 'Which keyword is used to define a function in Python?', '["func", "define", "def", "function"]', 'def');
```

---

## 5. Setup Instructions
1. **Database:** Install MySQL, create the `placement_portal` DB, and run `schema.sql`.
2. **Node.js:** Run `npm install express body-parser mysql2 express-session`.
3. **Python:** Ensure Python 3 is installed.
4. **Run:** Start the server with `node server.js` and visit `http://localhost:3000`.