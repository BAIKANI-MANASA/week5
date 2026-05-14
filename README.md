# Blog App - Backend

## Overview

This repository contains the backend for the Blog App. It is an Express.js API server using MongoDB via Mongoose, with JWT authentication, role-based authorization, and Cloudinary image upload support.

## Setup and Commands

1. Initialize Git repository
   ```bash
   git init
   ```

2. Create `.gitignore`
   - Ignore `node_modules`, `.env`, and other local files.

3. Install dependencies
   ```bash
   npm install
   ```

4. Install dotenv for environment variables
   ```bash
   npm install dotenv
   ```

5. Create `.env` file
   - Copy the example file or create manually.
   ```bash
   cp .env.example .env
   ```

6. Update `.env`
   ```env
   DB_URL=mongodb://localhost:27017/blog-backend
   PORT=4000
   JWT_SECRET=your-super-secret-jwt-key
   CLOUD_NAME=your-cloudinary-cloud-name
   API_KEY=your-cloudinary-api-key
   API_SECRET=your-cloudinary-api-secret
   ```

7. Start the server
   ```bash
   node server.js
   ```

8. Start the server with Nodemon (optional)
   ```bash
   npx nodemon server.js
   ```

## Project Structure

```
BLOG-APP-BACKEND/
├── APIs/               # Route handlers and route definitions
│   ├── AdminAPI.js
│   ├── AuthorAPI.js
│   ├── UserAPI.js
│   └── CommonAPI.js
├── config/             # Configuration files
│   ├── cloudinary.js
│   ├── multer.js
│   └── cloudinaryUpload.js
├── middlewares/        # Custom middleware
│   ├── checkAuthor.js
│   └── verifyToken.js
├── models/             # MongoDB schemas
│   ├── ArticleModel.js
│   └── UserModel.js
├── services/           # Business logic and reusable services
│   └── authService.js
├── .env                # Environment variables (local)
├── server.js           # Main server entry point
└── package.json        # Dependencies and scripts
```

## Features

- RESTful API for users, authors, and admins
- JWT-based authentication
- Role-based authorization
- User registration and login
- Article creation, update, and retrieval
- Comments on articles
- Admin user and article management
- Cloudinary image uploads
- Password hashing and validation

## API Endpoints

### Authentication
- `POST /common-api/login` - login
- `GET /common-api/logout` - logout
- `GET /common-api/check-auth` - verify token
- `PUT /common-api/change-password` - change password

### User APIs
- `POST /user-api/users` - register user
- `GET /user-api/articles` - get all active articles
- `GET /user-api/article/:id` - get single article
- `PUT /user-api/articles` - add comment

### Author APIs
- `POST /author-api/users` - register author
- `POST /author-api/articles` - create article
- `GET /author-api/articles/:authorId` - get author articles
- `PUT /author-api/articles` - update article

### Admin APIs
- `GET /admin-api/dashboard/stats` - dashboard statistics
- `GET /admin-api/users` - list users
- `GET /admin-api/articles` - list articles
- `PUT /admin-api/users/block/:userId` - block user
- `PUT /admin-api/users/unblock/:userId` - unblock user
- `PUT /admin-api/articles/activate/:articleId` - activate article
- `PUT /admin-api/articles/deactivate/:articleId` - deactivate article

## Database Models

### User Model
```javascript
{
  firstName: String,
  lastName: String,
  email: { type: String, unique: true },
  password: String,
  role: { type: String, enum: ['USER', 'AUTHOR', 'ADMIN'] },
  profileImageUrl: String,
  isActive: Boolean
}
```

### Article Model
```javascript
{
  author: { type: ObjectId, ref: 'user' },
  title: String,
  category: String,
  content: String,
  comments: [{
    user: { type: ObjectId, ref: 'user' },
    comment: String
  }],
  isArticleActive: Boolean
}
```

## Registration and Login Flow

- Registration and login are shared for `USER` and `AUTHOR`.
- Client uses separate API endpoints for role selection.
- Role is assigned by the backend route, not by client input.

## Running Locally

```bash
node server.js
```

Then open `http://localhost:4000` or the configured port.

## Testing

Use Postman, Thunder Client, or curl to test endpoints.

## Notes

- Use ES6 modules (`type: module` in package.json)
- Configure CORS for frontend origin
- Hash passwords with `bcryptjs`
- Store uploads on Cloudinary
