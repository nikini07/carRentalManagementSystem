# Car Rental Management System

## Project Overview
This project was developed as part of a **university assessment** for the module *Object-Oriented Programming with C++*.  
The **Car Rental Management System** is a console-based program that demonstrates core C++ concepts including **classes, encapsulation, file handling, and modular design**.  

The system provides functionalities for both **administrators** and **customers** to manage cars, customers, and bookings effectively. Data persists across sessions through **text-based serialization and deserialization**.

---

## System Specification
### Core Features
#### 1. Admin Functionalities
- View all cars in the system  
- Add new cars (ID, brand, model, type, year, capacity, rate per day, availability)  
- Update or delete existing car records  
- View all registered customers  
- Add new customers  
- Update or delete customer records  
- View all bookings in the system  
- Update or delete bookings  
- Car availability automatically updates when bookings are added/deleted  

#### 2. Customer Functionalities
- View available cars  
- Book a car by providing car ID, customer ID, and rental dates  
- View previous bookings (filtered by customer ID)  

#### 3. Booking System
- Each booking includes: Booking ID, Car ID, Customer ID, Start Date, End Date  
- Bookings update car availability to **not available**  
- Deleting a booking resets car availability to **available**  
- Booking records are editable (change car, customer, or dates)  

#### 4. File Handling
- Data stored in plain text files:  
  - `cars.txt`  
  - `customers.txt`  
  - `bookings.txt`  
- Custom `serialize()` and `deserialize()` methods  
- Data written back immediately after any change  

#### 5. Data Structures
- Uses **vectors** for Car, Customer, and Booking collections  
- Classes with encapsulated member variables and getters/setters  

---

## Design and Implementation
### File Structure
Persistent storage is maintained using plain text files where each record is serialized on a separate line. These are loaded at startup and updated after every modification.

#### Cars File – `cars.txt`
Format:  C001,Toyota,Allion,Sedan,2020,5,45.00,1
#### Customers File – `customers.txt`
Format:  CustomerID,Name,ContactInfo
Example:  CU001,John Doe,0771234567
#### Bookings File – `bookings.txt`
Format:  BookingID,CarID,CustomerID,StartDate,EndDate
Example:  B001,C001,CU001,10-04-2025,14-04-2025

## Project Structure
<img width="452" height="229" alt="image" src="https://github.com/user-attachments/assets/ac2bb9cf-6257-4827-b1dd-29503a2576ac" />
<img width="461" height="365" alt="image" src="https://github.com/user-attachments/assets/c70fdf6d-4df4-4096-a163-87603aad3905" />

## Future Enhancements
- GUI version
- Database support instead of text files
-	Enhanced error handling and input validation

---

## Author

This project was submitted as part of coursework
BSc (Hons) Computer Science
