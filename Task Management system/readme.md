# Task Management System

## Project Overview
The Task Management System is a backend application developed using Node.js, Express.js and MongoDB. It helps users create, view, update, delete and manage tasks efficiently.

## Technologies Used
- Node.js
- Express.js
- MongoDB
- Mongoose
- JavaScript
- Postman

## Project Folder Structure

```text
task-management-system/
│
├── config/
│   └── db.js
│
├── models/
│   └── Task.js
│
├── controllers/
│   └── taskController.js
│
├── routes/
│   └── taskRoutes.js
│
├── middleware/
│   └── errorHandler.js
│
├── server.js
├── .env
├── .gitignore
├── package.json
└── README.md
```

## Features

1. Create a new task.
2. View all tasks.
3. View a single task.
4. Update task details.
5. Delete tasks.
6. Search tasks by title or description.
7. Filter tasks by status.
8. Filter tasks by priority.
9. Sort tasks.
10. Pagination.
11. Input validation.
12. Error handling.
13. MongoDB database connection.

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd task-management-system
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Configure Environment Variables

Create a `.env` file in the root folder.

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/task_management
```

### Step 4: Start the Application

```bash
npm run dev
```

The server will run at:

http://localhost:5000

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/tasks | Create a task |
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/:id | Get task by ID |
| PUT | /api/tasks/:id | Update a task |
| DELETE | /api/tasks/:id | Delete a task |
| GET | /api/tasks/summary | Get task summary |

## Search, Filter and Sorting

### Search Tasks

```text
GET /api/tasks?search=Node
```

### Filter by Status

```text
GET /api/tasks?status=Pending
```

### Filter by Priority

```text
GET /api/tasks?priority=High
```

### Sort Tasks

```text
GET /api/tasks?sort=createdAt&order=desc
```

### Pagination

```text
GET /api/tasks?page=1&limit=5
```

## Task Status

- Pending
- In Progress
- Completed

## Task Priority

- Low
- Medium
- High

## Testing

All API endpoints can be tested using Postman.

The MongoDB database can be checked using MongoDB Shell (mongosh).

Useful MongoDB commands:

```javascript
show dbs
use task_management
show collections
db.tasks.find()
```

## Database

Database Name: `task_management`

Collection Name: `tasks`

## Error Handling

The application handles:
- Invalid task IDs.
- Missing task titles.
- Invalid task data.
- Server errors.
- Database errors.

## Author

Developed as part of the Task Management System Milestone Project.

## Conclusion

This project demonstrates backend development using Node.js, Express.js and MongoDB, including CRUD operations, database connectivity, search, filtering, sorting, pagination and API testing.