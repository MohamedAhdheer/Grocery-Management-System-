@@ -0,0 +1,112 @@
# 🛒 FreshCo – Grocery E-commerce Management System

FreshCo is a full-stack **Java-based web application** developed as an academic project using the **MVC architecture**. It provides a complete grocery e-commerce platform with role-based access for customers, employees, and administrators.

🧑‍🎓 **Note:** This project was developed for academic purposes and is not hosted live.

---

## 📌 Overview

FreshCo offers:

- 🛍️ Product browsing and order placement for customers
- 👥 Role-based registration and login for employees and admins
- ✅ Strict form validations and secure access
- 🧩 Clean MVC architecture to separate logic, views, and data handling

---

## 👥 User Roles

| Role      | Email Format         | Permissions                              |
|-----------|----------------------|------------------------------------------|
| Customer  | Any valid email      | Browse products, manage cart, place orders |
| Employee  | `@emp.freshco.lk`    | Handle deliveries, view assigned tasks   |
| Admin     | `@adm.freshco.lk`    | Full access: manage users, products, orders |

---

## ✅ Form Validation Rules

### Common (All Users)
- **Phone Number**: Exactly 10 digits  
- **Password**: Minimum 8 characters, must match confirmation  
- **Date of Birth**: Age must be over 20  

### Admin / Employee
- **Email Format**:  
  - Admin → `@adm.freshco.lk`  
  - Employee → `@emp.freshco.lk`

### Driver (Employee subtype)
- **NIC Number**: 12 digits  
- **License Number**: 12 digits  
- **Vehicle Number**: Max 11 characters  

---

## ⚙️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript (JSX-style structure)  
- **Backend:** Java (Servlets using MVC)  
- **Database:** MySQL  
- **Architecture:** MVC (Model-View-Controller)

---

## 📁 Folder Structure (Example)

```

FreshCo/
├── src/
│   ├── controllers/        # Java Servlets
│   ├── models/             # POJOs & DB logic
│   ├── views/              # JSP or HTML templates
├── web/
│   ├── css/
│   ├── js/
│   └── images/
├── database/
│   └── freshco.sql
├── WEB-INF/
│   └── web.xml
└── README.md

```

---

## 🔑 Core Features

- 👤 Role-based user registration & login
- 🛒 Grocery product listing with cart system
- 📦 Order placement and tracking
- 🔐 Secure field validation and session handling
- 🛠 Admin dashboard for full control

---

## 🚀 How to Run (Localhost Only)

1. **Open in IDE:** Import the project into IntelliJ or Eclipse.
2. **Set up Server:** Configure and run using Apache Tomcat.
3. **Import Database:** Load `freshco.sql` into your MySQL environment.
4. **Update Config:** Set DB credentials in your Java config or DAO classes.
5. **Access via Browser:** Use defined routes to access the platform (`/login`, `/register`, etc.)

---

## 🎓 Academic Info

> ✅ **Project Completed**  
> 🏫 Developed for academic submission only  
> ❌ Not deployed or hosted online  
> 📅 Completed: 2024


## 📄 License

MIT License — Free for educational use.  
Please credit if reused or adapted.
