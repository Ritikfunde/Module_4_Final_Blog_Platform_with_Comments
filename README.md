# InkWell — Blog Platform with Comments

**Module 4 Final Project**  
A full-stack blogging platform where users can register, log in, publish posts, edit or delete their own posts, and comment on community posts.

## Project overview

This project demonstrates the main requirements shown in the Module 4 task:

- User registration, login and authentication
- Create, read, update and delete blog posts
- Comment section for user interaction
- RESTful backend APIs
- MongoDB database integration
- Responsive frontend connected to backend APIs

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB with Mongoose |
| Authentication | JWT and bcryptjs |
| API style | REST |

## Folder structure

```text
module-4-blog-platform/
├── config/
│   └── db.js
├── middleware/
│   └── auth.js
├── models/
│   ├── Comment.js
│   ├── Post.js
│   └── User.js
├── public/
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── routes/
│   ├── authRoutes.js
│   ├── commentRoutes.js
│   └── postRoutes.js
├── .env.example
├── .gitignore
├── package.json
├── README.md
└── server.js
```

## Requirements

- Node.js 18 or later
- npm
- MongoDB running locally, or a MongoDB Atlas connection string

## Run locally

1. Extract the ZIP and open the project folder in VS Code.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root. Copy the values from `.env.example` and add your MongoDB connection string and a private JWT secret.

   ```env
   PORT=5000
   MONGODB_URI=mongodb://127.0.0.1:27017/module4_blog_platform
   JWT_SECRET=your_long_random_secret
   JWT_EXPIRES_IN=7d
   ```

4. Start MongoDB if you are using a local database.
5. Start the app:

   ```bash
   npm run dev
   ```

   Or use `npm start` for normal startup.

6. Open **http://localhost:5000** in your browser.

> The application needs a reachable MongoDB database before the server starts. For MongoDB Atlas, use the connection string from your own cluster and allow your development IP in Atlas Network Access.

## How to use

1. Select **Get started** and register with your name, email and password.
2. Log in and select **New post** or **Write a story**.
3. Add a title and story content, then publish.
4. Open a story to read it and add a comment.
5. The post author can edit or delete their own post.
6. A comment author can delete their own comment.
7. Log out using the top navigation.

## REST API reference

Base URL: `http://localhost:5000/api`

### Authentication

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/auth/register` | Public | Create an account |
| POST | `/auth/login` | Public | Log in and receive a JWT |
| GET | `/auth/me` | JWT | Get current user |

Register body:

```json
{ "name": "Ritik", "email": "ritik@example.com", "password": "secret123" }
```

Login body:

```json
{ "email": "ritik@example.com", "password": "secret123" }
```

### Blog posts

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| GET | `/posts` | Public | List all posts |
| GET | `/posts/:postId` | Public | Get one post and its comments |
| POST | `/posts` | JWT | Create a post |
| PUT | `/posts/:postId` | JWT, owner | Update your post |
| DELETE | `/posts/:postId` | JWT, owner | Delete your post and its comments |

Post body:

```json
{ "title": "My first story", "content": "This is the content of my blog post." }
```

### Comments

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/posts/:postId/comments` | JWT | Add a comment |
| DELETE | `/posts/:postId/comments/:commentId` | JWT, author | Delete your comment |

Comment body:

```json
{ "text": "Thanks for sharing this!" }
```

For protected endpoints, send this request header:

```text
Authorization: Bearer YOUR_JWT_TOKEN
```

## Data models

- **User:** name, email, hashed password, timestamps
- **Post:** title, content, author reference, timestamps
- **Comment:** text, post reference, author reference, timestamps

## Security and validation

- Passwords are hashed with bcryptjs; plain-text passwords are not stored.
- JWT is required for protected endpoints.
- Users can only edit/delete their own posts.
- Users can only delete their own comments.
- Required fields and basic length limits are validated.
- `.env` is ignored by Git. Never commit real secrets or database credentials.

## GitHub upload

1. Create a new empty repository on GitHub, for example `module-4-blog-platform`.
2. Extract this ZIP.
3. Open a terminal in the extracted project folder and run:

   ```bash
   git init
   git add .
   git commit -m "Complete Module 4 blog platform with comments"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/module-4-blog-platform.git
   git push -u origin main
   ```

   Replace `YOUR-USERNAME` with your GitHub username and use your repository URL.

## Suggested GitHub repository details

**Repository name:** `module-4-blog-platform`

**Short description:**  
`Full-stack blog platform with JWT authentication, CRUD blog posts, comments, and MongoDB integration using Node.js and Express.js.`

**Topics:**  
`nodejs`, `expressjs`, `mongodb`, `mongoose`, `jwt-authentication`, `blog-application`, `rest-api`, `full-stack-development`, `html`, `css`, `javascript`

## Important before submission

- Add your own MongoDB URI to `.env` locally; do not upload `.env`.
- Run through registration, login, post creation, edit/delete, and commenting before submitting.
- Add screenshots of your running application to the repository if your internship portal asks for proof.
- This is a complete starter implementation, but it has not been deployed or connected to your personal MongoDB account. Test it locally with your own database first.
