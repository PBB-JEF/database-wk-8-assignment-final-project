# 🏥 Clinic Booking System Database

## 📘 Overview
This project implements a relational database for managing clinic appointments, doctors, patients, and room allocations. It is designed using MySQL and follows best practices in normalization, constraint enforcement, and relationship modeling.

## 🎯 Objectives
- Create a structured and scalable schema for a clinic booking system.
- Enforce data integrity using primary keys, foreign keys, and unique constraints.
- Model real-world relationships such as doctor specializations, patient appointments, and room scheduling.

## 🗂️ Schema Summary

| Table            | Description                                      |
|------------------|--------------------------------------------------|
| `Specializations`| Medical specialties (e.g., Cardiology, Pediatrics) |
| `Doctors`        | Doctor profiles linked to specializations        |
| `Patients`       | Patient records with contact and birth info      |
| `Rooms`          | Clinic rooms with capacity and unique numbers    |
| `Appointments`   | Bookings linking patients, doctors, rooms, and time |

## 🔗 Relationships
- **One-to-Many**: 
  - `Specializations → Doctors`
  - `Doctors → Appointments`
  - `Patients → Appointments`
  - `Rooms → Appointments`
- **Constraints**:
  - `PRIMARY KEY` on all tables
  - `FOREIGN KEY` linking related entities
  - `UNIQUE` constraints to prevent double-booking of doctors and rooms

## 🛠️ Setup Instructions

1. Open MySQL Workbench or your preferred SQL environment.
2. Run the provided `.sql` script to:
   - Create the database `ClinicBookingSystem`
   - Create all required tables
   - Define relationships and constraints

## 📄 SQL Highlights

```sql
CREATE DATABASE ClinicBookingSystem;
USE ClinicBookingSystem;

-- Example: Doctors table
CREATE TABLE Doctors (
    doctor_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(20),
    specialization_id INT NOT NULL,
    FOREIGN KEY (specialization_id) REFERENCES Specializations(specialization_id)
);
