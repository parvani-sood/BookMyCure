# BookMyCure - Doctor Appointment Booking System

**BookMyCure** is a full-stack web application that simplifies doctor appointment booking, providing a seamless healthcare experience. It supports three distinct user roles — Patients, Doctors, and Admins — each with tailored access and functionalities to efficiently manage appointments, profiles, and payments.

---

## 🔑 User Roles & Authentication

- **Patient:**  
  - Register and securely log in to the platform.  
  - Browse available doctors and book appointments easily.  
  - Cancel appointments when needed.  
  - Make payments securely using Razorpay integration.  
  - Manage and update personal profile information.

- **Doctor:**  
  - Log in to access a dedicated dashboard with key metrics like total earnings, patient count, and appointments.  
  - View a detailed list of all appointments, including patient details, age, and payment method.  
  - Update appointment statuses by marking them as *completed* or *cancelled*.  
  - Edit and manage personal profile details, including availability status and professional information.

- **Admin:**  
  - Access an overview dashboard showing aggregated statistics: total earnings, number of appointments, patients across all doctors, and recent bookings.  
  - View and manage all appointments, with the ability to cancel bookings if necessary.  
  - Add new doctors by entering comprehensive details and uploading profile pictures.  
  - Manage the list of all doctors, including updating their availability status either from the admin panel or reflecting changes made by doctors themselves.

---

## 📁 Project Structure

bookmycure/
├── admin/
│ ├── components/
│ ├── pages/
│ ├── hooks/
│ ├── utils/
│ └── adminServer.js
├── frontend/
│ ├── components/
│ ├── pages/
│ ├── hooks/
│ ├── constants/
│ ├── assets/
│ └── main.jsx
├── backend/
│ ├── controllers/
│ ├── middleware/
│ ├── models/
│ ├── routes/
│ ├── utils/
│ └── server.js


- **admin/** – Admin panel frontend and backend logic for managing doctors, appointments, and platform analytics.  
- **frontend/** – Patient and doctor-facing UI built with React.js.  
- **backend/** – API server handling authentication, business logic, database operations, and Razorpay payment processing.

---

## 🛠️ Tech Stack

| Layer           | Technologies                           |
|-----------------|-------------------------------------|
| Frontend        | React.js                            |
| Backend         | Node.js, Express.js                 |
| Database        | MongoDB                            |
| Authentication  | JSON Web Token (JWT)                |
| Payment Gateway | Razorpay                          |
| Notifications   | react-toastify                      |
| Deployment      | Render                             |
| Testing         | Postman, Thunder Client             |

---

## ⚙️ Environment Variables Setup

### Frontend (`frontend/.env`)

VITE_BACKEND_URL=your_backend_api_url
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id


### Backend (`backend/.env`)

MONGODB_URI=your_mongodb_connection_string
CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key
ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password
JWT_SECRET=your_jwt_secret
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
CURRENCY=


### Admin (`admin/.env`)

VITE_BACKEND_URL=your_backend_api_url
VITE_CURRENCY=


---

## 🚀 Getting Started

For each folder (`frontend`, `backend`, `admin`), run these commands separately:

```bash
cd <folder-name>
npm install
npm run dev

---

🌐 Live Demo
Frontend (Patient & Doctor Interface):
https://bookmycure-frontend.onrender.com/

Admin Panel (Doctor Management Included):
https://bookmycure-admin.onrender.com/






