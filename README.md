<div align="center">

# 🎓 LearnSphere

**A full-stack Learning Management System for creating, selling and taking online video courses.**

Instructors build courses with video lectures and sell them through Stripe.
Students browse, buy and learn, and their progress is tracked lecture by lecture.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-RTK_Query-764ABC?logo=redux&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Stripe](https://img.shields.io/badge/Payments-Stripe-635BFF?logo=stripe&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Media-Cloudinary-3448C5?logo=cloudinary&logoColor=white)

</div>

---

## 📑 Table of contents

- [Features](#-features)
- [Tech stack](#-tech-stack)
- [How it works](#-how-it-works)
- [Project structure](#-project-structure)
- [Getting started](#-getting-started)
- [Environment variables](#-environment-variables)
- [API reference](#-api-reference)
- [Roadmap](#-roadmap)

---

## ✨ Features

### 👩‍🎓 For students
- **Sign up and log in** with secure, JWT-based sessions stored in an HTTP-only cookie
- **Browse published courses** on the home page
- **Search and filter** courses by category, and sort them by price
- **Course detail page** with description, lecture list and a free preview lecture
- **Buy a course** through **Stripe Checkout** (prices in INR)
- **Course player** with lecture navigation and a built-in video player
- **Progress tracking**: each lecture you watch is recorded, and you can mark a course as completed or not completed
- **My Learning** page listing every course you've enrolled in
- **Profile page** where you can update your name and profile photo
- **Light and dark mode**

### 👨‍🏫 For instructors
- **Admin dashboard** with total sales, total revenue and a course price chart
- **Create and edit courses** with title, subtitle, rich-text description, category, level, price and thumbnail
- **Lecture management**: add, edit and remove lectures, upload lecture videos and mark lectures as free previews
- **Publish or unpublish** a course with one click

---

## 🛠 Tech stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React 18, Vite, React Router, Redux Toolkit and RTK Query |
| **UI** | Tailwind CSS, shadcn/ui (Radix UI), Lucide icons, Sonner toasts, React Quill, React Player, Recharts |
| **Backend** | Node.js, Express |
| **Database** | MongoDB with Mongoose |
| **Auth** | JSON Web Tokens in HTTP-only cookies, bcrypt password hashing |
| **Media storage** | Cloudinary (thumbnails, profile photos, lecture videos) with Multer for uploads |
| **Payments** | Stripe Checkout and Stripe webhooks |

---

## ⚙️ How it works

```mermaid
flowchart LR
    S[Student] -->|browse, buy, learn| C[React client]
    I[Instructor] -->|create courses| C
    C -->|REST API + JWT cookie| A[Express API]
    A --> DB[(MongoDB)]
    A -->|upload media| CL[Cloudinary]
    A -->|create checkout session| ST[Stripe]
    ST -->|webhook: payment completed| A
```

**Buying a course**

1. The student clicks **Buy course**, and the API creates a Stripe Checkout session.
2. The student pays on Stripe's hosted page.
3. Stripe calls the `/api/v1/purchase/webhook` endpoint. The API marks the purchase as completed,
   enrols the student and unlocks all lectures.
4. The student is redirected to the course player.

---

## 📁 Project structure

```
LearnSphere/
├── client/                      # React frontend (Vite)
│   └── src/
│       ├── app/                 # Redux store and root reducer
│       ├── features/
│       │   ├── authSlice.js     # Logged-in user state
│       │   └── api/             # RTK Query APIs: auth, course, purchase, progress
│       ├── components/          # Navbar, protected routes, rich-text editor, shadcn/ui components
│       ├── layout/              # Main layout
│       └── pages/
│           ├── student/         # Home, search, course detail, course player, my learning, profile
│           └── admin/           # Dashboard, course and lecture management
│
└── server/                      # Express backend
    ├── controllers/             # User, course, purchase and progress logic
    ├── models/                  # User, Course, Lecture, CoursePurchase, CourseProgress
    ├── routes/                  # API routes
    ├── middlewares/             # isAuthenticated (JWT check)
    ├── utils/                   # Cloudinary, Multer, token generation
    ├── database/db.js           # MongoDB connection
    └── index.js                 # Server entry point
```

---

## 🚀 Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- A MongoDB database, for example a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- A [Cloudinary](https://cloudinary.com/) account
- A [Stripe](https://stripe.com/) account (test mode is fine)

### 1. Clone the repository

```bash
git clone https://github.com/roshinireddy454/LearnSphere.git
cd LearnSphere
```

### 2. Start the backend

```bash
cd server
npm install
```

Create a `server/.env` file (see [Environment variables](#-environment-variables)), then run:

```bash
npm run dev
```

The frontend expects the API at `http://localhost:8080`, so set `PORT=8080`.

### 3. Start the frontend

In a second terminal:

```bash
cd client
npm install
npm run dev
```

Open **http://localhost:5173**.

### 4. Test payments locally (optional)

Use the [Stripe CLI](https://stripe.com/docs/stripe-cli) to forward webhooks to your local server:

```bash
stripe listen --forward-to localhost:8080/api/v1/purchase/webhook
```

Copy the `whsec_...` signing secret it prints into `WEBHOOK_ENDPOINT_SECRET`. Then pay with the test
card `4242 4242 4242 4242`, any future expiry date and any CVC.

---

## 🔐 Environment variables

Create `server/.env`:

```env
PORT=8080
MONGO_URI=your_mongodb_connection_string
SECRET_KEY=a_long_random_string_for_jwt

# Cloudinary
CLOUD_NAME=your_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret

# Stripe
STRIPE_SECRET_KEY=sk_test_...
WEBHOOK_ENDPOINT_SECRET=whsec_...
```

| Variable | Purpose |
| --- | --- |
| `PORT` | Port the API listens on (the client expects `8080`) |
| `MONGO_URI` | MongoDB connection string |
| `SECRET_KEY` | Secret used to sign JWTs |
| `CLOUD_NAME`, `API_KEY`, `API_SECRET` | Cloudinary credentials for image and video uploads |
| `STRIPE_SECRET_KEY` | Stripe secret key for creating checkout sessions |
| `WEBHOOK_ENDPOINT_SECRET` | Stripe webhook signing secret |

> ⚠️ Never commit your `.env` file. It is already listed in `.gitignore`.

---

## 📡 API reference

All routes are prefixed with `/api/v1`. 🔒 means the route requires a logged-in user.

### User — `/user`
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/register` | Create an account |
| `POST` | `/login` | Log in and set the auth cookie |
| `GET` | `/logout` | Log out |
| `GET` | `/profile` 🔒 | Get the current user and enrolled courses |
| `PUT` | `/profile/update` 🔒 | Update name and profile photo |

### Courses — `/course`
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/` 🔒 | Create a course |
| `GET` | `/` 🔒 | List the instructor's own courses |
| `GET` | `/published-courses` | List all published courses |
| `GET` | `/search` 🔒 | Search courses by text, category and price order |
| `GET` | `/:courseId` 🔒 | Get a course |
| `PUT` | `/:courseId` 🔒 | Edit a course (with thumbnail upload) |
| `PATCH` | `/:courseId` 🔒 | Publish or unpublish a course |
| `POST` | `/:courseId/lecture` 🔒 | Add a lecture |
| `GET` | `/:courseId/lecture` 🔒 | List a course's lectures |
| `POST` | `/:courseId/lecture/:lectureId` 🔒 | Edit a lecture |
| `GET` | `/lecture/:lectureId` 🔒 | Get a lecture |
| `DELETE` | `/lecture/:lectureId` 🔒 | Remove a lecture |

### Purchases — `/purchase`
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/checkout/create-checkout-session` 🔒 | Start a Stripe Checkout session |
| `POST` | `/webhook` | Stripe webhook that confirms payments |
| `GET` | `/course/:courseId/detail-with-status` 🔒 | Course details plus whether the user bought it |
| `GET` | `/` 🔒 | All completed purchases |

### Progress — `/progress`
| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/:courseId` 🔒 | Get your progress in a course |
| `POST` | `/:courseId/lecture/:lectureId/view` 🔒 | Mark a lecture as viewed |
| `POST` | `/:courseId/complete` 🔒 | Mark the course as completed |
| `POST` | `/:courseId/incomplete` 🔒 | Mark the course as not completed |

### Media — `/media`
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/upload-video` | Upload a lecture video to Cloudinary |

---

## 🗺 Roadmap

- Course reviews and ratings
- Completion certificates
- Quizzes and assignments
- Moving hard-coded URLs (`localhost:8080`, `localhost:5173`) into environment variables for easier deployment

> Live classes, quizzes, certificates and more are being built in the follow-up project
> **[CollabSphere](https://github.com/roshinireddy454/CollabSphere)**.

---

<div align="center">

Made with ❤️ by [@roshinireddy454](https://github.com/roshinireddy454)

</div>
