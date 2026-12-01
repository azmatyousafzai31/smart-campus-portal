# Smart Campus Portal

A full-stack university management portal developed as a collaborative academic project. The application provides role-based access for administrators, faculty, monitors, and students, with modules for attendance, fee management, notices, user administration, and dashboard views.

## Project Structure

```text
smart-campus-portal/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── package.json
│   └── server.js
└── frontend/
    ├── app/
    │   ├── dashboards/
    │   ├── login/
    │   └── page.js
    ├── components/
    ├── public/
    └── package.json
```

## Technology Stack

**Frontend**
- Next.js 16
- React 19
- JavaScript
- Tailwind CSS 4
- Axios
- Papa Parse

**Backend**
- Node.js
- Express 5
- MongoDB with Mongoose
- JSON Web Tokens (JWT)
- bcryptjs
- dotenv

## Main Modules

- Authentication and role-based access control
- Admin dashboard and user management
- Attendance management
- Fee management
- Notices and announcements
- Separate dashboard areas for administrators, faculty, monitors, and students
- University landing page and information sections

## Getting Started

### Prerequisites
- Node.js and npm
- MongoDB instance

### Backend

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory and configure the environment variables required by the application (for example, the MongoDB connection string and JWT secret). Do not commit real credentials.

Start the backend:

```bash
npm run dev
```

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by the Next.js development server.

> Configuration values and API URLs should be checked against the current source before deployment. No production credentials are included in this repository.

## Team Contributions

This was developed collaboratively with a fellow student. I contributed to both frontend and backend development, working on application interfaces and server-side functionality alongside my teammate. The work was shared; this repository is presented as a team project, not as an individual, sole-authorship project.

## Project Status

Academic portfolio project. Review environment configuration and test the current code before deploying to production.
