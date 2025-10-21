# 🏨 HotelBooking Pro – Hotel Management System

A modern **hotel management and booking system** designed to simplify hotel operations and enhance guest experience.  
Built with **Java (Spring Boot)**, **PostgreSQL**, and **React.js**, this web app provides a clean, responsive admin dashboard for managing rooms, bookings, and customers efficiently.

🔗 **Live Demo:** [HotelBooking Pro](https://hotelbooking-pro-ren5e87.public.builtwithrocket.new/)

---

## 🌟 Key Features

### 🔐 User Authentication
- Secure **Admin Login** with JWT authentication.
- Role-based access for Admin and Staff.
- Logout and session handling included.

### 🏠 Dashboard Overview
- Displays live statistics:
  - Total Rooms, Available Rooms, Total Bookings
  - Today’s Check-ins & Check-outs
  - Occupancy Rate and Pending Bookings
- Real-time data updates and analytics cards.

### 🛏️ Hotel Management Functions
- **View Available Rooms** – See real-time room status and availability.
- **Book a Room** – Create new guest reservations with date and room selection.
- **Cancel Booking** – Manage booking cancellations and process refunds.
- **Display All Bookings** – View and filter all reservations and customer data.
- **Add New Room** – Add rooms with type, pricing, and amenities.

### ⚡ Quick Actions
- Emergency Booking
- Room Status Update
- Check-in Guest
- Generate Reports (Booking and Revenue)

### 📊 Recent Activity Feed
- Displays the latest system events such as:
  - New bookings
  - Guest check-ins/check-outs
  - Room updates or cancellations

---

## 🧠 Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | React.js, Redux, Tailwind CSS |
| **Backend** | Java, Spring Boot, Spring Security, Hibernate |
| **Database** | PostgreSQL |
| **Authentication** | JWT (JSON Web Tokens) |
| **Deployment** | Built with Rocket – Hosted on [hotelbooking-pro-ren5e87.public.builtwithrocket.new](https://hotelbooking-pro-ren5e87.public.builtwithrocket.new/) |

---

## ⚙️ Getting Started

Follow these steps to run the app locally:

### Prerequisites
- Java 11+
- Node.js and npm
- PostgreSQL installed and running

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your_username/hotelbooking-pro.git
   cd hotelbooking-pro
   ```
2. **Set Up the Backend**
   ```bash
   cd backend
   ```
Configure your PostgreSQL credentials in application.properties
   Run:
   ```bash
./mvnw spring-boot:run
   ```

Set Up the Frontend
   ```bash
cd ../frontend
npm install
npm start
   ```

Open your browser at http://localhost:3000

---

### 🧾 Usage

Login as Admin to access the dashboard.

Use navigation tabs to manage rooms, bookings, and reports.

Monitor check-ins, occupancy rate, and activities in real-time.

---

### 🤝 Contributing

Contributions are welcome!
To contribute:

Fork the repository

Create a feature branch

Commit your changes

Push and open a pull request

---

### 📄 License

This project is licensed under the MIT License.
© 2025 HotelBooking Pro. All rights reserved.

---
