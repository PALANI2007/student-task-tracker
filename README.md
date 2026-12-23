# Student Task Tracker

A simple and responsive web application designed to help students manage their daily tasks, organize activities, and track their progress.

## 🚀 Live Demo

https://student-task-tracker-7s8p.onrender.com
## 📌 GitHub Repository

https://github.com/PALANI2007/student-task-tracker/

## 🛠️ Technologies Used

- Python
- Flask
- SQLite
- HTML
- CSS
- Docker
- Git & GitHub
- Render

## ✨ Features

- Add new tasks
- View all tasks
- Edit existing tasks
- Delete tasks
- Mark tasks as completed or pending
- Search tasks by title
- Set task priorities (High, Medium, Low)
- Set due dates
- Dashboard statistics
- Track task completion progress

## 📂 Project Structure

```text
student-task-tracker/
│
├── database/
│   └── tasks.db
│
├── static/
│   └── style.css
│
├── templates/
│   ├── index.html
│   └── edit_task.html
│
├── app.py
├── database.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/PALANI2007/student-task-tracker.git
```

### 2. Navigate to the Project Folder

```bash
cd student-task-tracker
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

## 🐳 Run Using Docker

### Build Docker Image

```bash
docker build -t student-task-tracker .
```

### Run Docker Container

```bash
docker run -d -p 5000:5000 --name task-tracker student-task-tracker
```

Open:

```text
http://localhost:5000
```

## 🗄️ Database

SQLite is used to store task information.

Each task contains:

- Task ID
- Title
- Description
- Priority
- Due Date
- Completion Status

## ☁️ Deployment

The application is deployed using Render.

Docker images are published to Docker Hub.

## 🎯 Project Objective

The main objective of this project is to help students organize their academic and personal activities in one place while learning Python web development, database management, Docker containerization, Git, GitHub, and cloud deployment.

## 👨‍💻 Author

**Palanivel M**

GitHub: [PALANI2007](https://github.com/PALANI2007)

---

⭐ If you find this project useful, feel free to explore the repository!
