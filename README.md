# 🚀 QUEUELESS  
### A Smart Virtual Queue Management System  
> No Lines. No Chaos. Just Seamless Flow.

⭐ Actively seeking Java Full Stack Developer opportunities ⭐

Queueless is a full-stack web application designed to eliminate physical waiting lines by introducing a secure and scalable virtual queue management system. Users can book queue tokens online, track their position, and submit feedback, while administrators can efficiently manage services, queues, and analytics. This project demonstrates real-world problem solving, clean system design, and end-to-end Java full stack development skills.

---

## System Architecture

React Frontend communicates with Spring Boot REST APIs, which interact with a MySQL database. Authentication and authorization are handled using JWT tokens.

React Frontend → Spring Boot Backend → MySQL Database  
JWT-based authentication secures all protected routes.

---

## Key Features

User Features:
- Secure user registration and login using JWT authentication
- View available service centers and departments
- Join a virtual queue and receive a token number
- View token history and queue status
- Submit feedback after service
- Responsive and smooth user interface

Admin Features:
- Role-based admin authentication
- Manage service centers and departments
- Monitor active queues
- View feedback and analytics dashboards
- Send announcements and notifications
- Simulate and manage queue flow

---

## Technology Stack

Frontend:
- React.js
- Tailwind CSS
- Axios
- React Router DOM
- Framer Motion
- Recharts
- Heroicons
- Vite

Backend:
- Java 21
- Spring Boot 3.x
- Spring Web (REST APIs)
- Spring Security
- JWT (JSON Web Token)
- Spring Data JPA
- Hibernate ORM
- BCrypt Password Encoder
- Lombok

Database:
- MySQL
- Hibernate ORM

Tools & Utilities:
- Maven
- Git & GitHub
- Postman
- IntelliJ IDEA
- Visual Studio Code
- MySQL Workbench
- Node.js & npm

---

## Security Implementation

The application uses stateless JWT-based authentication. User passwords are encrypted using BCrypt before storing in the database. Role-based access control ensures that users and admins have separate permissions. Spring Security protects all backend APIs, and CORS is configured to allow secure communication between frontend and backend.

---

## Project Structure

Queueless  
├── backend  
│   ├── controller  
│   ├── service  
│   ├── repository  
│   ├── entity  
│   ├── security  
│   └── config  
├── frontend  
│   ├── pages  
│   ├── components  
│   ├── routes  
│   ├── utils  
│   └── assets  

---

## How to Run the Project

Backend:
cd backend  
mvn spring-boot:run  
Application runs on http://localhost:8080

Frontend:
cd frontend  
npm install  
npm run dev  
Application runs on http://localhost:5173

---

## API Testing

All REST APIs were tested using Postman, including authentication, queue management, feedback submission, and admin operations.

---

## Future Enhancements

- Real-time queue tracking using WebSocket or Server-Sent Events
- SMS and Email notifications
- QR-code based token verification
- Cloud deployment on AWS or Azure
- Multi-branch service center support
- Advanced analytics and reporting

---

## Learning Outcomes

- Designed and developed a complete Java Full Stack application
- Implemented secure authentication using JWT and Spring Security
- Built RESTful APIs with Spring Boot
- Used Hibernate ORM for database interaction
- Developed responsive UI using React and Tailwind CSS
- Applied role-based access control and secure coding practices

---

## Author

Duggirala Sai Koushya
Java Full Stack Developer  

Email: saikoushya.dd@gmail.com
LinkedIn: https://www.linkedin.com/in/sai-koushya/

If this project interests you or aligns with your team’s needs, feel free to connect.
