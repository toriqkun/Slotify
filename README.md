# Slotify - Schedule Library Ordering Time and In Fact Yours

**Slotify** is a web application designed to manage and organize user data such as tech stacks, experiences, and projects—with seamless media upload support via Cloudinary, clean UI using Tailwind CSS, and a modular server structure using Express.

This project focuses on simplicity, scalability, and a smooth user experience, including animated transitions between authentication pages and persistent form data during validation errors.

---

## 🚀 Features

- User authentication (Register & Login)
- Animated transitions between login and register pages
- Error handling with alert popups (with auto-filled input fields after error)
- Cloudinary-based image upload (no multer)
- Responsive UI using Tailwind CSS with `darkMode: 'class'`
- Organized folder structure (Controllers, Routes, Views)
- Supports management of Tech Stack, Experience, and Project entries
- Clean Express backend with modular controllers

---

## 🛠️ Tech Stack

**Frontend**
- HTML / Handlebars (HBS) / View Engine
- Tailwind CSS (compiled using Tailwind CLI)
- Dark mode toggle via CSS class

**Backend**
- Node.js  
- Express.js  
- Cloudinary for file uploads  
- Database PostgreSQL, Neon

---


---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/toriqkun/Slotify.git
```

### **2. Setup Backend**

```
cd Bookus-be
npm install
```

Create `.env`:

```
PORT=3000
DB_URI=<your_database_uri>
CLOUDINARY_CLOUD_NAME=<cloud_name>
CLOUDINARY_API_KEY=<api_key>
CLOUDINARY_API_SECRET=<api_secret>
SESSION_SECRET=<session_secret>
```

Run Prisma:

```
npx prisma migrate dev
npm run dev
```

### **3. Setup Frontend**

```
cd Bookus-fe
npm install
npm run dev
```

---

## 🧠 Error Handling & User Experience
- Errors are displayed using alert popups
- Forms automatically keep previous input values after validation errors
- Login/Register pages include smooth animations to improve UX
- Clean and minimal UI using Tailwind
