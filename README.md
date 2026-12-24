# VybeHub – Social Media Platform

A modern, full-stack social media application built with React, Node.js, Express.js, MongoDB, and Socket.IO. VybeHub enables users to connect, share moments, chat in real time, and discover exciting content.

![VybeHub Home](./docs/home-screen.png)

## 🌐 Live Demo

**Try VybeHub now:** https://vybe-have-fun.vercel.app/

---

## 🎯 Overview

VybeHub is a social networking platform that brings social interactions, media sharing, and real-time communication together.

Users can create accounts, customize their profiles, upload image and video posts, share short-form videos called Loops, create temporary Stories, follow other users, and communicate through private messaging.

The backend is built using Node.js and Express.js, MongoDB for persistent data storage, Cloudinary for media hosting, and Socket.IO for real-time communication.

---

## ✨ Key Features

### 👤 Authentication & User Management

- **Sign Up / Sign In** – User registration and login with bcryptjs password hashing.
- **JWT Authentication** – Token-based authentication using HTTP-only cookies.
- **Protected Routes** – Authentication middleware to verify users before accessing protected APIs.
- **Forgot Password** – OTP-based password reset through email using Nodemailer.
- **User Profiles** – Customize profiles with:
  - Profile picture
  - Bio and professional information
  - Gender details
- **Follow / Unfollow** – Connect with other users.
- **Suggested Users** – Discover users to follow.
- **User Search** – Search users by name or username.
- **Online Status** – Real-time online user tracking using Socket.IO.

### 📸 Posts

Share images and videos with captions.

- **Create Posts** – Upload photos and videos with captions.
- **Media Support** – Upload media using Multer and Cloudinary.
- **Like / Unlike** – Interact with posts.
- **Comments** – Add comments to posts.
- **Save Posts** – Bookmark and unsave posts.
- **Post Feed** – Fetch posts with author and comment information.
- **Delete Posts** – Delete posts with ownership verification.
- **Cloudinary Cleanup** – Delete associated cloud media when deleting a post.

![VybeHub Posts & Feed](./docs/feed-screen.png)

### 🎬 Loops (Short Videos / Reels)

Short-form video content for quick entertainment.

- **Create Loops** – Upload short videos with captions.
- **Cloud Media Storage** – Store uploaded media on Cloudinary.
- **Like / Unlike** – Interact with loops.
- **Comments** – Add comments to loops.
- **Loop Feed** – Fetch loops with author and comment information.

### 📖 Stories

Share temporary image and video content.

- **Create Stories** – Upload image and video stories.
- **Auto Expiry** – MongoDB TTL configuration for story documents after 24 hours.
- **Viewer Tracking** – Track users who view a story.
- **Story Viewing** – Fetch stories from followed users.
- **Story Replacement** – Replace an existing story when uploading a new one.

### 💬 Real-Time Messaging

Instant one-to-one messaging powered by Socket.IO.

- **Private Conversations** – One-to-one messaging between users.
- **Text Messages** – Send text messages.
- **Media in Messages** – Share images in conversations.
- **Message Persistence** – Store messages in MongoDB.
- **Conversation Management** – Maintain conversations between participants.
- **Message History** – Retrieve previous messages.
- **Online Indicators** – Track connected users.
- **Real-Time Delivery** – Deliver new messages through Socket.IO when the receiver is online.

![VybeHub Messages](./docs/messages-screen.png)

### 🔔 Notifications

Stay updated with social interactions.

- **Notification Types:**
  - Post likes
  - Post comments
  - Loop likes
  - Loop comments
  - User follows
- **Real-Time Alerts** – Deliver notifications through Socket.IO.
- **Notification Persistence** – Store notifications in MongoDB.
- **Read / Unread Status** – Track notification status.
- **Notification Center** – Fetch notifications for the logged-in user.

### 🔍 Search & Discovery

- **User Search** – Find users by name or username.
- **Suggested Users** – Discover new people to follow.
- **Profile Discovery** – View other users' profiles.

### 📱 User Interface

- React-based frontend.
- Redux Toolkit for application state management.
- Tailwind CSS for styling.
- React Router for navigation.
- Socket.IO Client for real-time updates.

---

## 🏗️ Tech Stack

### Frontend

- **React 19** – UI library.
- **Vite** – Development server and build tool.
- **Redux Toolkit** – State management.
- **Tailwind CSS** – Styling framework.
- **React Router** – Client-side navigation.
- **Socket.IO Client** – Real-time communication.
- **Axios** – HTTP requests.
- **React Icons** – Icons.
- **React Spinners** – Loading indicators.

### Backend

- **Node.js** – JavaScript runtime.
- **Express.js** – REST API development.
- **MongoDB** – NoSQL database.
- **Mongoose** – Database modeling and operations.
- **Socket.IO** – Real-time communication.
- **JWT** – Authentication tokens.
- **Bcryptjs** – Password hashing.
- **Nodemailer** – Email service for OTP.
- **Cloudinary** – Image and video hosting.
- **Multer** – File upload handling.
- **Cookie Parser** – Cookie management.
- **CORS** – Cross-Origin Resource Sharing.

---

## 📂 Project Structure

```text
VybeHub/
│
├── backend/
│   ├── config/
│   │   ├── cloudinary.js
│   │   ├── db.js
│   │   ├── Mail.js
│   │   └── token.js
│   │
│   ├── controllers/
│   │   ├── auth.controllers.js
│   │   ├── loop.controllers.js
│   │   ├── message.controllers.js
│   │   ├── post.controllers.js
│   │   ├── story.controllers.js
│   │   └── user.controllers.js
│   │
│   ├── middlewares/
│   │   ├── isAuth.js
│   │   └── multer.js
│   │
│   ├── models/
│   │   ├── conversation.model.js
│   │   ├── loop.model.js
│   │   ├── message.model.js
│   │   ├── notification.model.js
│   │   ├── post.model.js
│   │   ├── story.model.js
│   │   └── user.model.js
│   │
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── loop.routes.js
│   │   ├── message.routes.js
│   │   ├── post.routes.js
│   │   ├── story.routes.js
│   │   └── user.routes.js
│   │
│   ├── public/
│   ├── socket.js
│   ├── index.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── docs/
│   ├── home-screen.png
│   ├── feed-screen.png
│   └── messages-screen.png
│
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js
- MongoDB (local or MongoDB Atlas)
- npm
- Cloudinary account
- Gmail account with App Password for email functionality

### Backend Setup

**1. Navigate to the backend directory**

```bash
cd backend
```

**2. Install dependencies**

```bash
npm install
```

**3. Create a `.env` file inside the backend directory**

```env
PORT=5000
NODE_ENV=development

MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

EMAIL=your_email
EMAIL_PASS=your_gmail_app_password

FRONTEND_URL=http://localhost:5173
```

**4. Start the backend server**

```bash
npm run dev
```

The backend runs on:

`http://localhost:5000`

### Frontend Setup

**1. Navigate to the frontend directory**

```bash
cd frontend
```

**2. Install dependencies**

```bash
npm install
```

**3. Create a `.env` file inside the frontend directory**

```env
VITE_SERVER_URL=http://localhost:5000
```

**4. Start the frontend development server**

```bash
npm run dev
```

The frontend runs on:

`http://localhost:5173`

**5. Build for production**

```bash
npm run build
```

---

## 📡 API Endpoints

The backend exposes REST APIs for authentication, users, posts, loops, stories, and messaging.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register a new user |
| POST | `/api/auth/signin` | Login |
| GET | `/api/auth/signout` | Logout |
| POST | `/api/auth/sendOtp` | Send password reset OTP |
| POST | `/api/auth/verifyOtp` | Verify OTP |
| POST | `/api/auth/resetPassword` | Reset password |

### User

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/user/current` | Get current logged-in user |
| GET | `/api/user/suggested` | Get suggested users |
| GET | `/api/user/getProfile/:userName` | Get user profile |
| GET | `/api/user/follow/:targetUserId` | Follow or unfollow a user |
| GET | `/api/user/followingList` | Get following list |
| GET | `/api/user/search` | Search users |
| POST | `/api/user/editProfile` | Update user profile |
| GET | `/api/user/getAllNotifications` | Get all notifications |
| POST | `/api/user/markAsRead` | Mark notifications as read |

### Posts

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/post/upload` | Upload a new post |
| GET | `/api/post/getAll` | Fetch all posts |
| GET | `/api/post/like/:postId` | Like or unlike a post |
| GET | `/api/post/saved/:postId` | Save or unsave a post |
| POST | `/api/post/comment/:postId` | Add a comment |
| DELETE | `/api/post/delete/:postId` | Delete a post |

### Loops

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/loop/upload` | Upload a new loop |
| GET | `/api/loop/getAll` | Fetch all loops |
| GET | `/api/loop/like/:loopId` | Like or unlike a loop |
| POST | `/api/loop/comment/:loopId` | Add a comment |

### Stories

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/story/upload` | Upload a story |
| GET | `/api/story/getAll` | Fetch stories from followed users |
| GET | `/api/story/getByUserName/:userName` | Get stories by username |
| GET | `/api/story/view/:storyId` | View a story |

### Messages

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/message/send/:receiverId` | Send a message |
| GET | `/api/message/getAll/:receiverId` | Get conversation messages |
| GET | `/api/message/prevChats` | Get previous chats |

---

## 🔐 Backend Implementation

The backend follows a modular structure with separate routes, controllers, models, middleware, and configuration files.

### Authentication & Authorization

- JWT token generation and verification.
- HTTP-only cookie-based authentication.
- Password hashing and comparison using bcryptjs.
- Protected routes using custom authentication middleware.
- OTP-based password recovery.

### Database Management

- MongoDB integration using Mongoose.
- Schema-based data modeling.
- ObjectId references between related collections.
- Mongoose `populate()` for retrieving related documents.
- Persistent storage of users, posts, loops, stories, conversations, messages, and notifications.

### Media Management

- Multipart file uploads using Multer.
- Cloudinary integration for image and video hosting.
- Cloudinary media deletion when deleting posts.

### Real-Time Communication

- Socket.IO server configuration.
- Online user tracking using socket IDs.
- Real-time message delivery.
- Real-time notification events.

### Story Expiration

- MongoDB TTL index configuration.
- Story documents configured to expire after 24 hours.

---

## 🌐 Real-Time Features – Socket.IO

Socket.IO enables real-time updates between connected users.

### Main Events

| Event | Purpose |
|---|---|
| `connection` | Handle a new socket connection |
| `getOnlineUsers` | Broadcast the list of online users |
| `newMessage` | Deliver a message to an online receiver |
| `newNotification` | Deliver a notification in real time |
| `disconnect` | Remove disconnected users from online tracking |

### Online User Tracking

- Users are mapped to their active socket IDs.
- Online user lists are broadcast when users connect.
- Disconnected users are removed from online tracking.
- Messages and notifications are persisted in MongoDB in addition to real-time delivery.

---

## 📊 Database Models

The application uses Mongoose schemas to organize and manage MongoDB documents.

### User Model

Stores account and profile information.

- Name, username, email, and password.
- Profile image, bio, profession, and gender.
- Followers and following references.
- Posts, saved posts, loops, and story references.
- OTP and password recovery fields.

### Post Model

Stores user-generated posts.

- Author reference.
- Media URL and media type.
- Caption.
- Likes array.
- Embedded comments with author references.
- Timestamps.

### Loop Model

Stores short-form video content.

- Author reference.
- Media URL.
- Caption.
- Likes and comments.
- Timestamps.

### Story Model

Stores temporary stories.

- Author reference.
- Media URL and media type.
- Viewers array.
- Creation date and TTL expiration configuration.

### Message Model

Stores individual messages.

- Sender reference.
- Receiver reference.
- Text message.
- Image URL.
- Timestamps.

### Conversation Model

Maintains conversations between users.

- Participants array.
- References to messages.
- Timestamps.

### Notification Model

Stores social notifications.

- Sender and receiver references.
- Notification type.
- Notification message.
- Related post or loop reference.
- Read/unread status.

---

## 🎯 Future Enhancements

- [ ] Add comprehensive request validation.
- [ ] Add file size and MIME-type restrictions for uploads.
- [ ] Introduce rate limiting and stronger authentication security.
- [ ] Implement centralized error handling.
- [ ] Add pagination for posts, loops, and notifications.
- [ ] Implement typing indicators in messaging.
- [ ] Add group messaging.
- [ ] Improve feed personalization.
- [ ] Add advanced search filters.
- [ ] Add story replies and interactions.

---

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome. Feel free to open an issue or submit a pull request.

---

## 👨‍💻 Original Developer

**SATVIK**
** & **
**YASH**

---

## 🙏 Acknowledgments

- React and Vite communities.
- Node.js and Express.js.
- MongoDB and Mongoose.
- Socket.IO.
- Cloudinary.
- Tailwind CSS.

---

**Happy Vybing! 🎉**
