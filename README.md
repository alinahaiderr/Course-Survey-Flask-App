# Course Survey Flask App

A simple web application built with Flask and SQLite to collect and analyze student feedback on courses.

## Features

- **Submit Surveys:**  
  Students enter their email, select a course, and answer a set of survey questions.  
  Duplicate submissions for the same course are prevented.  

- **Store Results:**  
  Responses are stored in an SQLite database with two tables:  
  - `Survey` (email, course code)  
  - `Answer` (survey_id, question_id, answer_value)  

- **Analyze Feedback:**  
  Results are displayed per course, showing average scores for each question.  
  Scores are mapped to closest qualitative answers (e.g., "Agree", "Neutral").  

## Tech Stack

- **Backend:** Flask (Python)  
- **Database:** SQLite  
- **Frontend:** Jinja2 templates (HTML)  

## Project Structure


## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/CourseSurveyFlaskApp.git
cd CourseSurveyFlaskApp

CREATE TABLE Course (
    course_code TEXT PRIMARY KEY,
    course_name TEXT
);

CREATE TABLE Question (
    question_id INTEGER PRIMARY KEY AUTOINCREMENT,
    question_text TEXT
);

CREATE TABLE Survey (
    survey_id INTEGER PRIMARY KEY AUTOINCREMENT,
    email TEXT,
    course_code TEXT,
    FOREIGN KEY(course_code) REFERENCES Course(course_code)
);

CREATE TABLE Answer (
    answer_id INTEGER PRIMARY KEY AUTOINCREMENT,
    survey_id INTEGER,
    question_id INTEGER,
    answer_value INTEGER,
    FOREIGN KEY(survey_id) REFERENCES Survey(survey_id),
    FOREIGN KEY(question_id) REFERENCES Question(question_id)
);

pip install flask
python app.py
 
 The app will be available at http://127.0.0.1:5000/.

How It Works
Navigate to /survey to submit feedback.

Navigate to /results to see courses.

Click a course to see average ratings per question.