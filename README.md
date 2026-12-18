# Learning Management System (LMS) – Full Stack Web Application

A full-stack Learning Management System (LMS) designed to provide an interactive online learning platform where students can explore courses, enroll, watch video lectures, track their learning progress, and rate courses. Educators can create and manage courses, organize learning content, and monitor student enrollments and earnings through a dedicated dashboard.

The application uses a role-based architecture with separate interfaces for students and educators, integrated authentication, MongoDB data persistence, cloud-based media storage, and Stripe payment processing.

## 🚀 Key Features

### 👨‍🎓 Student Module

- **User Authentication:** Secure sign-up, sign-in, and user session management using Clerk.
- **Course Discovery:** Browse and explore available published courses.
- **Course Details:** View course descriptions, pricing, educator information, chapters, and lecture details.
- **Course Enrollment:** Purchase courses through Stripe Checkout.
- **Online Learning:** Watch course lectures using YouTube video integration.
- **Learning Progress Tracking:** Mark lectures as completed and maintain individual course progress.
- **My Enrollments:** View and access purchased courses.
- **Course Ratings:** Submit ratings for enrolled courses.
- **Responsive Interface:** Access the learning platform through a responsive user interface.

### 👨‍🏫 Educator Module

- **Educator Authorization:** Upgrade a regular user account to an educator role.
- **Course Creation:** Create courses with titles, descriptions, pricing, discounts, and thumbnails.
- **Chapter Management:** Add, remove, collapse, and organize course chapters.
- **Lecture Management:** Add lectures with titles, durations, video URLs, and free-preview settings.
- **Rich Text Editing:** Create formatted course descriptions using Quill Editor.
- **Course Management:** View courses created by the logged-in educator.
- **Educator Dashboard:** Monitor total courses, student enrollments, and earnings.
- **Student Management:** View students enrolled in educator-created courses and their purchase information.

### 💳 Payment Integration

- Stripe Checkout integration for course purchases.
- Dynamic course pricing with discount calculations.
- Purchase record creation and payment status tracking.
- Stripe webhooks to process successful and failed payments.
- Automatic course enrollment after successful payment confirmation.

### ☁️ Cloud and Media Management

- Cloudinary integration for course thumbnail storage.
- Multer for handling image uploads.
- MongoDB for storing application data.
- Clerk webhooks for synchronizing user information.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js 18, JavaScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Routing | React Router DOM |
| HTTP Requests | Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | Clerk |
| Authorization | Role-based middleware |
| Payment Gateway | Stripe |
| Media Storage | Cloudinary |
| File Upload | Multer |
| Rich Text Editor | Quill |
| Video Integration | YouTube |
| Notifications | React Toastify |
| Deployment Configuration | Vercel |

---

## 🏗️ Application Architecture

The application follows a client-server architecture.

```text
                 LEARNING MANAGEMENT SYSTEM
                            |
              +-------------+-------------+
              |                           |
         FRONTEND                      BACKEND
         React.js                     Node.js
              |                       Express.js
              |                           |
       React Router                 API Routes
              |                           |
       App Context                 Controllers
              |                           |
       Axios Requests             Authentication
              |                    & Authorization
              |                           |
              +-------------+-------------+
                            |
                    External Services
                            |
           +----------------+----------------+
           |                |                |
        MongoDB           Clerk            Stripe
           |                |                |
       Course Data     Authentication     Payments
       User Data       User Webhooks       Webhooks
       Progress
           |
       Cloudinary
      Media Storage
```

### Application Workflow

**1. User Authentication**

- Users authenticate through Clerk.
- Clerk manages authentication and user sessions.
- User information is synchronized with MongoDB through Clerk webhooks.
- Educator access is determined through the user's role metadata.

**2. Course Creation**

- Educators access the educator dashboard.
- They enter course information and create chapters and lectures.
- Course descriptions are formatted using Quill Editor.
- Course thumbnails are uploaded using Multer and stored in Cloudinary.
- Course information is saved in MongoDB.

**3. Course Discovery and Enrollment**

- Students browse published courses.
- They open course details and review the available content.
- When a student purchases a course, the backend creates a purchase record.
- Stripe Checkout handles the payment.
- Stripe webhooks update the purchase status and enroll the student after successful payment.

**4. Learning and Progress Tracking**

- Enrolled students access their purchased courses.
- They watch lectures through YouTube integration.
- When a lecture is completed, the frontend sends the course ID and lecture ID to the backend.
- The backend updates the student's course progress in MongoDB.
- Students can also submit course ratings.

**5. Educator Dashboard**

- Educators retrieve their created courses.
- Dashboard information is calculated using course and purchase records.
- Educators can monitor course counts, total earnings, and enrolled students.

---

## 📂 Project Structure

```text
lms-full-stack/
│
├── client/
│   │
│   ├── public/
│   │
│   ├── src/
│   │   ├── assets/
│   │   │
│   │   ├── components/
│   │   │   ├── educator/
│   │   │   └── student/
│   │   │
│   │   ├── context/
│   │   │   └── AppContext.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── educator/
│   │   │   │   ├── AddCourse.jsx
│   │   │   │   ├── Dashboard.jsx
│   │   │   │   ├── Educator.jsx
│   │   │   │   ├── MyCourses.jsx
│   │   │   │   └── StudentsEnrolled.jsx
│   │   │   │
│   │   │   └── student/
│   │   │       ├── Home.jsx
│   │   │       ├── CourseDetails.jsx
│   │   │       ├── CoursesList.jsx
│   │   │       ├── MyEnrollments.jsx
│   │   │       └── Player.jsx
│   │   │
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── vercel.json
│
├── server/
│   │
│   ├── configs/
│   │   ├── cloudinary.js
│   │   ├── mongodb.js
│   │   └── multer.js
│   │
│   ├── controllers/
│   │   ├── courseController.js
│   │   ├── educatorController.js
│   │   ├── userController.js
│   │   └── webhooks.js
│   │
│   ├── middlewares/
│   │   └── authMiddleware.js
│   │
│   ├── models/
│   │   ├── Course.js
│   │   ├── CourseProgress.js
│   │   ├── Purchase.js
│   │   └── User.js
│   │
│   ├── routes/
│   │   ├── courseRoute.js
│   │   ├── educatorRoutes.js
│   │   └── userRoutes.js
│   │
│   ├── server.js
│   ├── package.json
│   └── vercel.json
│
└── README.md
```

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js (LTS version recommended)
- npm
- MongoDB database
- Clerk account
- Cloudinary account
- Stripe account

### 1. Clone the Repository

```bash
git clone https://github.com/Anuradha011/lms-full-stack.git
```

Navigate into the project:

```bash
cd lms-full-stack
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
```

### 3. Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside both the `client` and `server` directories.

**Frontend – `client/.env`**

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_BACKEND_URL=http://localhost:5000
VITE_CURRENCY=INR
```

**Backend – `server/.env`**

```env
PORT=5000

MONGODB_URI=your_mongodb_connection_string

CLERK_SECRET_KEY=your_clerk_secret_key
CLERK_WEBHOOK_SECRET=your_clerk_webhook_secret

CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key

STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

CURRENCY=INR
```

Replace the placeholder values with credentials from your respective service accounts. Never commit actual API keys, secrets, or `.env` files to GitHub.

### 5. Run the Backend

From the `server` directory:

```bash
npm run server
```

The backend will run on:

```text
http://localhost:5000
```

### 6. Run the Frontend

From the `client` directory:

```bash
npm run dev
```

Vite will provide a local development URL, usually:

```text
http://localhost:5173
```

Open the URL in your browser to access the application.

---

## 🔗 API Endpoints

The backend exposes REST APIs for course management, user operations, and educator functionalities.

### Course APIs

Base URL: `/api/course`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/all` | Retrieve all published courses |
| GET | `/:id` | Retrieve course details by ID |

### User APIs

Base URL: `/api/user`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/data` | Retrieve authenticated user data |
| POST | `/purchase` | Initiate course purchase |
| GET | `/enrolled-courses` | Retrieve enrolled courses |
| POST | `/update-course-progress` | Update lecture completion |
| POST | `/get-course-progress` | Retrieve course progress |
| POST | `/add-rating` | Submit or update a course rating |

### Educator APIs

Base URL: `/api/educator`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/update-role` | Upgrade user role to educator |
| POST | `/add-course` | Create a new course |
| GET | `/courses` | Retrieve educator-created courses |
| GET | `/dashboard` | Retrieve educator dashboard data |
| GET | `/enrolled-students` | Retrieve enrolled student information |

### Webhook Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/clerk` | Handle Clerk user events |
| POST | `/stripe` | Handle Stripe payment events |

**Note:** Protected operations require appropriate authentication. Educator course-management routes additionally use educator-role authorization middleware.

---

## 🗄️ Database Models

The application uses MongoDB with Mongoose schemas.

| Model | Purpose |
|---|---|
| User | Stores user profiles and enrolled courses |
| Course | Stores course details, chapters, lectures, ratings and enrolled students |
| Purchase | Stores payment information and purchase status |
| CourseProgress | Tracks completed lectures for individual students |

### Course Model

The course schema includes:

- Course title and description
- Course thumbnail
- Course price and discount
- Educator reference
- Course chapters and lectures
- Published status
- Course ratings
- Enrolled students

### Course Progress Model

Tracks:

- User ID
- Course ID
- Completed lecture IDs
- Overall completion status

### Purchase Model

Tracks:

- Course ID
- User ID
- Purchase amount
- Payment status (`pending`, `completed`, or `failed`)
- Purchase timestamps

---

## 🔐 Authentication and Security

The project uses Clerk for authentication and role management.

- Clerk manages user authentication.
- User information is synchronized through webhook events.
- Educator privileges are stored in Clerk public metadata.
- Educator routes use authorization middleware to verify the user's role.
- Protected frontend API requests include authentication tokens.
- Stripe webhook signatures are verified before processing payment events.
- Environment variables are used for external service credentials.

---

## 🚀 Deployment

The repository includes Vercel configuration files for both frontend and backend deployment.

General deployment workflow:

1. Deploy the frontend from the `client` directory.
2. Deploy the backend from the `server` directory.
3. Configure all required environment variables in the deployment platform.
4. Configure the production MongoDB connection.
5. Set up Cloudinary credentials.
6. Configure Clerk's production authentication and webhook URLs.
7. Configure Stripe's production webhook endpoint.
8. Update the frontend backend URL to point to the deployed backend.

Make sure the production webhook URLs and allowed frontend origins are configured correctly.

---

## 🔮 Future Enhancements

Potential improvements for future versions include:

- Advanced course search, filtering, and categorization.
- Course completion certificates.
- Interactive quizzes and assessments.
- Student discussion forums.
- Educator analytics and performance reports.
- Email notifications for enrollment and course updates.
- Advanced learning recommendations.
- Course bookmarking and wishlists.
- Improved mobile learning experience.

---

## 👩‍💻 Author

**Anuradha Pradhan**

- GitHub: [Anuradha011](https://github.com/Anuradha011)
- Project Repository: [LMS Full Stack](https://github.com/Anuradha011/lms-full-stack)

---

## 📄 License

This project is available for educational and learning purposes. Add an explicit open-source license to the repository if you intend to grant others permission to reuse, modify, or distribute the code.
