# 🏢 Job Portal (MERN Stack)

A **Job Portal Application** built using the **MERN stack (MongoDB, Express.js, React, Node.js)**.  
It allows **Students** to apply for jobs and manage profiles, while **Recruiters** can post jobs, create companies, and manage applications.  
The project supports **secure authentication**, **role-based access**, and **image uploads** using **Multer + Cloudinary**.

---

## 🚀 Features

### 🔐 Authentication & Authorization
- Passwords hashed using **bcrypt**.
- **JWT-based authentication** for secure login.
- Role-based access control:
  - **Student**: Apply for jobs, view applications, manage profile.
  - **Recruiter**: Post jobs, create companies, manage applicants.

### 👤 Student Functionalities
- Register/Login with profile image upload.
- Edit personal profile (bio, skills, etc.).
- Search for jobs by title, company, or location.
- Apply for jobs.
- View all applied jobs.

### 🏢 Recruiter Functionalities
- Register/Login with profile image upload.
- Create and manage companies.
- Post jobs under a company.
- View all applications for a job.
- Accept/Reject applications.

### 📤 Image Upload
- **Multer** for handling file uploads.
- **Cloudinary** for cloud image storage.

---

## 🛠️ Tech Stack

**Frontend**
- React.js, Redux Toolkit
- Axios
- Tailwind CSS

**Backend**
- Node.js, Express.js
- JWT & bcrypt
- Multer & Cloudinary
- Mongoose

**Database**
- MongoDB Atlas

---

## ⚠️ Challenges Faced During Development
1. **Role-based authentication** – ensuring recruiters and students only access allowed features.  
2. **Image uploads** – integrating Multer and Cloudinary correctly.  
3. **Job application logic** – preventing multiple applications by the same student for one job.  
4. **Authorization for recruiters** – only the job creator should see/manage applications.  
5. **Search & filtering** – building efficient MongoDB queries for job search.  
6. **Error handling** – dealing with expired JWT tokens and duplicate records.  

---

## 🔮 Future Enhancements
- 📄 Resume Upload (PDF/DOC) for job applications.  
- 📊 Recruiter Dashboard with analytics.  
- 📢 Real-time notifications for application status.  
- 🔎 Advanced search (salary, remote, full-time).  
- 💬 In-app chat system (Recruiter ↔ Student).  
- 👨‍💻 Admin Panel for managing all users, jobs, companies.  

---

## 🏗️ Project Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/job-portal.git
cd job-portal
