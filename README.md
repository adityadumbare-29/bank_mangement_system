# Bank Management System

A Java-based Bank Management System developed using Java Swing for the user interface and MySQL for database management. The project simulates basic ATM and banking operations such as account creation, login, deposit, withdrawal, balance enquiry, and mini statement generation.

## Features

### User Registration
- Multi-page account opening form
- Personal details collection
- Additional details collection
- Account type selection
- Automatic Card Number generation
- Automatic PIN generation

### Login System
- Secure login using Card Number and PIN
- Validation through MySQL database

### Banking Operations
- Deposit Money
- Cash Withdrawal
- Fast Cash
- Balance Enquiry
- Mini Statement
- PIN Change
- Exit System

### Database Integration
- Stores customer details
- Stores login credentials
- Maintains transaction history
- Retrieves account information

## Technologies Used

- Java
- Java Swing
- JDBC
- MySQL
- IntelliJ IDEA
- JCalendar Library

## Project Structure

```
src/
│
├── Login.java
├── Signup.java
├── Signup2.java
├── Signup3.java
├── Deposit.java
├── Withdrawl.java
├── FastCash.java
├── BalanceEnquiry.java
├── Mini.java
├── PinChange.java
├── main_Class.java
├── Conn.java
│
└── icon/
    ├── bank.png
    ├── atm3.png
    ├── atm5.png
    └── other images
```

## Database Setup

### Create Database

```sql
CREATE DATABASE bankmanagementsystem;
USE bankmanagementsystem;
```

### Signup Table

```sql
CREATE TABLE signup(
formno VARCHAR(30),
name VARCHAR(50),
father_name VARCHAR(50),
dob VARCHAR(30),
gender VARCHAR(20),
email VARCHAR(100),
marital_status VARCHAR(20),
address VARCHAR(100),
city VARCHAR(50),
pincode VARCHAR(20),
state VARCHAR(50)
);
```

### Signup2 Table

```sql
CREATE TABLE signuptwo(
formno VARCHAR(30),
religion VARCHAR(30),
category VARCHAR(30),
income VARCHAR(30),
education VARCHAR(30),
occupation VARCHAR(30),
pan VARCHAR(30),
aadhar VARCHAR(30),
seniorcitizen VARCHAR(10),
existingaccount VARCHAR(10)
);
```

### Signup3 Table

```sql
CREATE TABLE signupthree(
formno VARCHAR(30),
account_type VARCHAR(50),
card_number VARCHAR(30),
pin VARCHAR(10),
facility VARCHAR(200)
);
```

### Login Table

```sql
CREATE TABLE login(
formno VARCHAR(30),
card_number VARCHAR(30),
pin VARCHAR(10)
);
```

### Bank Table

```sql
CREATE TABLE bank(
pin VARCHAR(10),
date VARCHAR(50),
type VARCHAR(20),
amount VARCHAR(20)
);
```

## How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/bank-management-system.git
```

2. Open project in IntelliJ IDEA

3. Add required libraries:
   - mysql-connector-java.jar
   - jcalendar.jar

4. Configure database connection in `Conn.java`

```java
Connection c = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/bankmanagementsystem",
    "root",
    "your_password"
);
```

5. Run

```java
Login.java
```

## Screenshots

Add screenshots of:
- Login Page
- Signup Page
- ATM Menu
- Deposit Screen
- Withdrawal Screen
- Mini Statement

## Future Improvements

- Transaction History Export
- Email Notifications
- Admin Dashboard
- Password Encryption
- Online Banking Features
- Account Transfer Facility

## Author

**Aditya Dumbare**

Java Developer | MCA Student

## License

This project is developed for learning and educational purposes.