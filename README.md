
# IIUM-Student-Expenses-Tracker
## Campus Sports Court and Equipment Booking System

### 1. Group Members

| No. | Name | Matric Number |
|---|---|---|
| 1. |ASNIMAA SURUURI BINTI MD TAJUDIN |2320288 |
| 2. | NUR NISA SYA'IRAH BINTI SUBKI LATIF |2424880 |
| 3. | RAHMAH ZAHRA URFA |2411820 |

### 2. Introduction

Managing personal finances is an important skill for university students, especially 
when they need to balance their daily expenses with their limited financial resources. 
At the International Islamic University Malaysia (IIUM), students have various daily 
expenses, including food, transportation, educational materials, and personal needs. 
However, keeping track of these expenses can be challenging when students do not have a 
systematic way to record and monitor their spending.

To address this issue, Student Personal Expense Tracker is proposed as a web-based 
application specifically designed for IIUM students. The system will be developed using
the Laravel framework and will provide a convenient platform for students to record, 
manage, and categorise their daily expenses.

In addition, the system will allow students to view their expense records and monthly 
expense summaries. Through this application, students can monitor their spending 
habits, manage their personal finances more effectively, and develop better financial 
management practices.


### 3. Problem Statement

Due to a variety of everyday costs, including food, transportation, educational 
supplies, and personal necessities, university students sometimes struggle to manage
their own budget. Students may find it challenging to comprehend their spending habits 
and successfully manage their finances without accurate expense tracking.

The following are the main problems that this project aims to address:

1. Difficulty in Recording Daily Expenses

Students may find it difficult to keep track of their daily spending when expenses are 
recorded manually or not recorded consistently.

2. Lack of Proper Expense Categorisation

Without a systematic method of categorising expenses, students may struggle to identify
how much money they spend on different needs, such as food, transportation, and
education.

3. Difficulty Monitoring Monthly Spending

Students may find it challenging to calculate and monitor their total monthly expenses 
without an organised record of their spending activities.

Therefore, the Student Personal Expense Tracker is proposed to provide a centralised 
platform that allows IIUM students to record, categorise, and monitor their personal 
expenses more systematically.


### 4. Project Objectives

The objectives of developing Student Personal Expense Tracker are:

1. To develop a web-based Personal Expense Tracker specifically for IIUM students using
the Laravel framework.

3. To provide a platform for students to record and manage their daily expenses
systematically.

4. To enable students to create, view, update, and delete their personal expense
records.

5. To organise student expenses into different categories, such as food,
transportation, education, and personal needs.

7. To provide monthly expense summaries to help students monitor their spending habits
and improve their personal financial management.


### 5. Features and Functionalities
SportCourtHub provides essential features based on CRUD (Create, Read, Update, Delete) operations and user authentication[cite: 1, 2]:
- **User Authentication:** Students and administrators can register, log in, and log out of the system[cite: 2].
- **View Courts & Equipment (Read):** Users can browse available IIUM sports courts (such as badminton and futsal courts) and sports equipment, including hourly rates and availability status.
- **Create Booking (Create):** Logged-in students can choose a court or equipment item, pick a date and time slot, and submit a new booking.
- **View & Edit Booking (Read & Update):** Students can view their booking list and update details such as the date or time slot.
- **Cancel Booking (Delete):** Students or administrators can cancel and remove an unwanted or invalid booking record.
- **Manage Facilities (Admin CRUD):** Administrators can add, view, update, and remove court or equipment listings.

### 6. Entity Relationship Diagram (ERD)
The Entity Relationship Diagram (ERD) below shows the main database tables and relationships for **SportCourtHub**[cite: 1]:
- **`users` to `bookings` (One-to-Many):** One student/user can make multiple bookings, while each booking belongs to one user.
- **`courts_and_equipment` to `bookings` (One-to-Many):** One court or sports equipment item can appear in many bookings over time.
![Entity Relationship Diagram](erd.png)

### 7. Sequence Diagram
The sequence diagram below illustrate how an IIUM student interacts with SportCourtHub when submitting a court booking through the Laravel Model-View-Controller (MVC) flow (Route -> Controller -> Model/Database -> Blade View).
![Sequence Diagram](sequence-diagram.png)

### 8. References
- Laravel. (2026). *Laravel documentation*. https://laravel.com/docs
- Otwell, T. (2026). *Laravel: The PHP framework for web artisans*. https://laravel.com


### 9. Mock-up Design
1. **Login & Registration Page**
   Allows students to sign in using their IIUM email and password before making reservations.
   ![Login Mock-up](1-login.png)

2. **Sports Courts & Equipment Page**
   Displays available courts (such as Badminton Court A and Futsal Court 1) and sports equipment with quick booking buttons.
   ![Courts List Mock-up](2-courts.png)

3. **Court Reservation Form Page**
   Enables students to choose a court or equipment item, select a date and time slot, and confirm a booking.
   ![Booking Form Mock-up](3-booking-form.png)

4. **My Bookings Management Page**
   Displays existing bookings with options to edit or cancel a reservation.
   ![My Bookings Mock-up](4-my-bookings.png)

   
### 10. Conclusion

In conclusion, the Student Personal Expense Tracker is proposed to help IIUM students 
manage their personal finances more effectively. The system will provide a convenient
platform for recording, organising, and monitoring daily expenses through different
categories.

By providing features such as expense management and monthly expense summaries, 
students will be able to understand their spending habits and keep track of their
financial activities. Overall, this project aims to encourage better financial 
management practices among IIUM students through a simple and user-friendly web-based 
application.
