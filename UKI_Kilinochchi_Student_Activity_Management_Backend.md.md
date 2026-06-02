# UKI Kilinochchi Student Activity Management Backend

## Backend Development Assignment

**Assignment Given Date:** 6th June 2026  
**Submission Deadline:**  11th June 2026 11:59pm

**Assignment Type:** Individual Backend Development Assignment  
**Viva Type:** Individual viva with live demo  

---

## Assignment Overview

You are hired as a **Backend Developer** for UKI Kilinochchi. UKI needs a backend system to manage students, courses, enrollments, tasks, results, and attendance.

This is a **backend-only assignment**. You do not need to create a frontend. Your backend should be tested using **Postman** or **Thunder Client**.

The system should support two main users:

1. Student/User
2. Admin

The student can register, log in, view available courses, enroll in a course, view assigned tasks, submit completed tasks, view results, and check their own attendance.

The admin can create courses, manage students, create tasks, review submissions, update results, and manage attendance.

---

## Real-Time System Storyline

A new student joins UKI Kilinochchi and wants to follow a course. First, the student should be able to register an account in the system. After registration, the student should log in using their email and password.

Once logged in, the student should be able to view all available courses created by the admin. The student can then enroll in a course. After enrollment, the student should be able to view only the tasks related to the enrolled course.

The admin is responsible for creating courses and tasks. When a course is created, students can see it. When a task is created under a course, enrolled students can view that task. After completing the task, the student should submit the task through the backend API.

The admin should then be able to view student task submissions, review them, add marks, give feedback, and update the result status. After the admin updates the result, the student should be able to view their result.

The admin should also manage student attendance. Attendance should be marked by course and student. A student should only be able to view their own attendance records.

By the end of this assignment, the backend should work like a real student activity management system where all important academic activities are handled through APIs.

---

## Technology Stack

Use the following technologies:

```text
Node.js
Express.js
MongoDB Atlas
Mongoose
dotenv
cors
bcryptjs
jsonwebtoken
nodemon
Postman or Thunder Client
Git
GitHub
```

---

## Required System Modules

The backend should include the following modules:

```text
1. Authentication Management
2. User / Student Management
3. Course Management
4. Course Enrollment Management
5. Task Management
6. Task Submission and Result Management
7. Attendance Management
```

---

## Required Folder Structure

Follow this folder structure:

```text
uki-student-activity-backend/
│
├── config/
│   └── db.js
│
├── models/
│   ├── User.js
│   ├── Course.js
│   ├── Enrollment.js
│   ├── Task.js
│   ├── TaskSubmission.js
│   └── Attendance.js
│
├── controllers/
│   ├── authController.js
│   ├── userController.js
│   ├── courseController.js
│   ├── enrollmentController.js
│   ├── taskController.js
│   ├── taskSubmissionController.js
│   └── attendanceController.js
│
├── routes/
│   ├── authRoutes.js
│   ├── userRoutes.js
│   ├── courseRoutes.js
│   ├── enrollmentRoutes.js
│   ├── taskRoutes.js
│   ├── taskSubmissionRoutes.js
│   └── attendanceRoutes.js
│
├── middleware/
│   ├── authMiddleware.js
│   └── roleMiddleware.js
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── server.js
```

---

## Module 1: Authentication Management

Before using the system, students and admins need accounts. A new student should be able to register. After registration, the student should log in and receive access to protected APIs. The admin should also log in and access admin-only APIs.

### Required Fields

```text
name
email
password
role
createdAt
```

### Required APIs

```text
POST /api/auth/register
POST /api/auth/login
GET  /api/auth/profile
```

---

## Module 2: User / Student Management

After a student registers, their profile should be stored in the system. The admin should be able to view and manage student accounts. The student should be connected with courses, enrollments, tasks, results, and attendance records.

### Required Fields

```text
studentId
name
email
phone
address
batch
role
status
createdAt
```

### Required APIs

```text
GET    /api/users
GET    /api/users/:id
PUT    /api/users/:id
DELETE /api/users/:id
```

---

## Module 3: Course Management

Before students can enroll, the admin should create courses. These courses should be visible to students after they log in. Students should not create, update, or delete courses. Only the admin should manage course data.

### Required Fields

```text
courseId
courseName
duration
instructorName
description
status
createdAt
```

### Required APIs

```text
POST   /api/courses
GET    /api/courses
GET    /api/courses/:id
PUT    /api/courses/:id
DELETE /api/courses/:id
```

---

## Module 4: Course Enrollment Management

After viewing available courses, a student should enroll in a course. Once enrolled, that student becomes connected to the course. This enrollment should decide which tasks and attendance records belong to the student.

### Required Fields

```text
studentId
courseId
enrollmentDate
status
createdAt
```

### Required APIs

```text
POST   /api/enrollments
GET    /api/enrollments
GET    /api/enrollments/student/:studentId
GET    /api/enrollments/course/:courseId
PUT    /api/enrollments/:id
DELETE /api/enrollments/:id
```

---

## Module 5: Task Management

After a course is created, the admin should create tasks for that course. Students should only view tasks related to the courses they are enrolled in.

### Required Fields

```text
taskId
courseId
title
description
dueDate
priority
status
createdAt
```

### Required APIs

```text
POST   /api/tasks
GET    /api/tasks
GET    /api/tasks/:id
GET    /api/tasks/course/:courseId
PUT    /api/tasks/:id
DELETE /api/tasks/:id
```

---

## Module 6: Task Submission and Result Management

After viewing assigned tasks, the student should complete and submit the task. The admin should review the submission, add marks, provide feedback, and update the result. The student should then be able to view the result.

### Required Fields

```text
studentId
taskId
courseId
submissionText
submissionLink
submittedDate
marks
feedback
resultStatus
createdAt
```

### Result Status Options

```text
Submitted
Reviewed
Passed
Needs Improvement
```

### Required APIs

```text
POST   /api/task-submissions
GET    /api/task-submissions
GET    /api/task-submissions/student/:studentId
GET    /api/task-submissions/task/:taskId
PUT    /api/task-submissions/:id
DELETE /api/task-submissions/:id
```

---

## Module 7: Attendance Management

The admin should mark attendance for students based on their enrolled courses. Attendance records should include the student, course, date, and status. Students should be able to view only their individual attendance records.

### Required Fields

```text
studentId
courseId
date
status
remarks
createdAt
```

### Attendance Status Options

```text
Present
Absent
Late
```

### Required APIs

```text
POST   /api/attendance
GET    /api/attendance
GET    /api/attendance/:id
GET    /api/attendance/student/:studentId
GET    /api/attendance/course/:courseId
PUT    /api/attendance/:id
DELETE /api/attendance/:id
```

---

## Development Order

Build the backend in this order:

```text
1. Basic Node.js and Express setup
2. MongoDB Atlas connection
3. Authentication module
4. User / Student module
5. Course module
6. Enrollment module
7. Task module
8. Task Submission and Result module
9. Attendance module
10. Final API testing
11. GitHub submission
```

---

## API Testing Requirement

Every API must be tested using Postman or Thunder Client.

Test the full real-time flow:

```text
1. Register a student
2. Login as student
3. Login as admin
4. Admin creates a course
5. Student views available courses
6. Student enrolls in a course
7. Admin creates tasks for the course
8. Student views course tasks
9. Student submits completed task
10. Admin reviews task submission
11. Admin updates marks and result
12. Student views result
13. Admin marks attendance
14. Student views individual attendance
```

Also test invalid data, duplicate data, protected routes, and role-based access.

---

## Git Branch Workflow

Use separate branches for each module:

```text
main
auth-schema
user-schema
course-schema
enrollment-schema
task-schema
task-submission-schema
attendance-schema
```

Each module should be developed in its own branch. After completing and testing one module successfully, merge that branch into the `main` branch.

The final submitted project should have all modules merged into the `main` branch.

---

## Individual Viva Requirement

Each student will have an **individual viva** for this assignment.

During the viva, you should explain your backend project clearly and show a live demo using Postman or Thunder Client.

You should be able to explain:

```text
1. The full project workflow
2. How registration and login work
3. How JWT authentication is used
4. How admin and student roles are handled
5. How courses are created and viewed
6. How students enroll in courses
7. How tasks are created and assigned
8. How students submit completed tasks
9. How admins update marks, feedback, and results
10. How attendance is managed
11. How students view their own attendance
12. How MongoDB Atlas stores the data
13. How models, controllers, routes, and middleware are organized
14. How each API was tested
15. How Git branches were used and merged
```

You should also explain the **struggles and challenges** you faced during development.

During the viva, be ready to talk about:

```text
Errors you faced
Bugs you fixed
MongoDB connection issues
Authentication issues
Route testing issues
Validation issues
Git branch or merge issues
What you learned from the assignment
What improvements you would add in the future
```

The viva is not only about showing that the project works. You should also prove that you understand the backend flow, the code structure, and the purpose of each module.

---

## Final Submission Requirements

Submit the final GitHub repository link before the deadline.

The repository should include:

```text
config folder
models folder
controllers folder
routes folder
middleware folder
server.js
package.json
package-lock.json
README.md
.gitignore
```

The repository should not include:

```text
node_modules
.env
MongoDB connection string
Database username
Database password
```

---

## Final Notes and Additional Instructions

- This is a backend-only assignment.
- No frontend is required.
- Assignment given date is **6th June 2026**.
- Submission deadline is **Thursday night, 11th June 2026**.
- Use MVC folder structure.
- Use MongoDB Atlas for database storage.
- Use JWT authentication.
- Use bcryptjs for password hashing.
- Use middleware for protected routes.
- Use role-based access for admin and student actions.
- Admin should manage courses, tasks, task results, attendance, users, and enrollments.
- Students should register, log in, view courses, enroll in courses, view tasks, submit tasks, view results, and view their own attendance.
- Every API should return clear success and error messages.
- Required fields must be validated before saving data.
- Duplicate IDs and duplicate enrollments should be handled properly.
- Every API must be tested using Postman or Thunder Client.
- Testing screenshots should be included in the README or submitted separately.
- Use separate Git branches for each schema/module.
- Merge completed and tested branches into the `main` branch.
- Add `.env` and `node_modules` inside `.gitignore`.
- Do not upload secrets or database credentials to GitHub.
- README should include project title, description, technology stack, folder structure, setup instructions, API endpoint list, testing notes, Git branch workflow, and viva explanation.
- Final code should be clean, organized, tested, and merged into the `main` branch before submission.
