# Fitness Class Booking System

A comprehensive Spring Boot web application for managing fitness class schedules, participant registrations, and attendance tracking.

## Features

- User registration and management
- Fitness class scheduling (Yoga, Gym, Zumba, Pilates, etc.)
- Class booking system with capacity management
- Attendance tracking
- Reports on class popularity and active users
- Web-based UI using Thymeleaf

## Tech Stack

- **Backend**: Spring Boot (Spring Web, Spring Data JPA, H2 database)
- **Database**: H2 (in-memory)
- **Frontend**: Thymeleaf with HTML/CSS/JavaScript
- **Build Tool**: Maven
- **Java Version**: 17

## Prerequisites

- Java 17 or higher
- Maven 3.6 or higher
- No database setup required (uses H2 in-memory)

## Project Structure

```
com.fitnessbooking
├── controller
│   ├── BookingController.java
│   ├── FitnessClassController.java
│   ├── UserController.java
│   └── WebController.java
├── model
│   ├── Booking.java
│   ├── FitnessClass.java
│   └── User.java
├── repository
│   ├── BookingRepository.java
│   ├── FitnessClassRepository.java
│   └── UserRepository.java
├── service
│   ├── BookingService.java
│   ├── FitnessClassService.java
│   └── UserService.java
└── FitnessBookingApplication.java
```

## Database Schema

### Users Table
- user_id (INT, PK, AUTO_INCREMENT)
- name (VARCHAR(50))
- email (VARCHAR(100), UNIQUE)
- contact_no (VARCHAR(20))
- join_date (TIMESTAMP)

### Classes Table
- class_id (INT, PK, AUTO_INCREMENT)
- title (VARCHAR(100))
- instructor (VARCHAR(50))
- category (VARCHAR(50))
- schedule_date (DATE)
- start_time (TIME)
- end_time (TIME)
- capacity (INT)

### Bookings Table
- booking_id (INT, PK, AUTO_INCREMENT)
- user_id (INT, FK)
- class_id (INT, FK)
- booking_date (TIMESTAMP)
- status (VARCHAR(20)) - Confirmed/Cancelled/Attended

## REST API Endpoints

### Users
- `GET /api/users` - Get all users
- `POST /api/users` - Add new user

### Classes
- `GET /api/classes` - Get all classes
- `GET /api/classes/{id}` - Get class details
- `POST /api/classes` - Add new class

### Bookings
- `POST /api/bookings` - Book a class
- `GET /api/bookings/user/{id}` - Get bookings by user
- `GET /api/bookings/class/{id}` - Get bookings for a class
- `GET /api/bookings/reports/popular-classes` - Popular classes report
- `GET /api/bookings/reports/active-users` - Active users report

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd fitness-booking
   ```

2. **No Database Setup Required**
   - The application uses H2 in-memory database
   - Data is automatically initialized on startup

3. **Build and Run**
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

4. **Access the Application**
   - Web UI: http://localhost:8080
   - API endpoints: http://localhost:8080/api/*

## Usage

1. Open http://localhost:8080 in your browser
2. Add users, classes, and make bookings through the web interface
3. View reports on popular classes and active users

## Future Enhancements

- User authentication and role-based access
- Real-time notifications
- Waitlist system for full classes
- Advanced reporting and analytics
- Mobile app integration
