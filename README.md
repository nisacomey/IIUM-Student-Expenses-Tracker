
# IIUM-Student-Expenses-Tracker
## Student Personal Expense Tracker

### 1. Group Members

| No. | Name | Matric Number |
|---|---|---|
| 1. |ASNIMAA SURUURI BINTI MD TAJUDIN |2320288 |
| 2. | NUR NISA SYA'IRAH BINTI SUBKI LATIF |2424880 |
| 3. | RAHMAH ZAHRA URFA |2411820 |

### 2. Introduction

Managing personal finances is an important skill for university students, especially when they need to balance their daily expenses with their limited financial resources. At the International Islamic University Malaysia (IIUM), students have various daily expenses, including food, transportation, educational materials, and personal needs. However, keeping track of these expenses can be challenging when students do not have a systematic way to record and monitor their spending.

To address this issue, Student Personal Expense Tracker is proposed as a web-based application specifically designed for IIUM students. The system will be developed using the Laravel framework and will provide a convenient platform for students to record, manage, and categorise their daily expenses.

In addition, the system will allow students to view their expense records and monthly expense summaries. Through this application, students can monitor their spending habits, manage their personal finances more effectively, and develop better financial management practices.


### 3. Problem Statement

Due to a variety of everyday costs, including food, transportation, educational supplies, and personal necessities, university students sometimes struggle to manage their own budget. Students may find it challenging to comprehend their spending habits and successfully manage their finances without accurate expense tracking.

The following are the main problems that this project aims to address:

1. Difficulty in Recording Daily Expenses

Students may find it difficult to keep track of their daily spending when expenses are recorded manually or not recorded consistently.

2. Lack of Proper Expense Categorisation

Without a systematic method of categorising expenses, students may struggle to identify how much money they spend on different needs, such as food, transportation, and education.

3. Difficulty Monitoring Monthly Spending

Students may find it challenging to calculate and monitor their total monthly expenses without an organised record of their spending activities.

Therefore, the Student Personal Expense Tracker is proposed to provide a centralised platform that allows IIUM students to record, categorise, and monitor their personal expenses more systematically.


### 4. Project Objectives

The objectives of developing Student Personal Expense Tracker are:

1. To develop a web-based Personal Expense Tracker specifically for IIUM students using the Laravel framework.

2. To provide a platform for students to record and manage their daily expenses systematically.

3. To enable students to create, view, update, and delete their personal expense records.

4. To organise student expenses into different categories, such as food,
transportation, education, and personal needs.

5. To provide monthly expense summaries to help students monitor their spending habits and improve their personal financial management.

### 5. Features and Functionalities
IIUM-Student-Expenses-Tracker provides core features based on CRUD (Create, Read, Update, Delete) operations and user authentication:
- **User Authentication:** Students can register, log in, and log out so their personal expense records stay private.
- **View Expenses & Summary (Read):** Students can view their monthly budget, total spending, remaining balance, and recorded expenses by category.
- **Add Expense (Create):** Logged-in students can enter an expense title, choose a category (food, transport, education, personal), set the amount and date, and save it.
- **Edit Expense (Update):** Students can update an existing expense record if the amount, category, date, or note needs correction.
- **Delete Expense (Delete):** Students can remove duplicate or wrong expense entries.
- **Manage Categories:** Students can organize expenses using clear categories for monthly reporting.

### 6. Entity Relationship Diagram (ERD)
The Entity Relationship Diagram (ERD) below shows the main database tables and relationships for **IIUM-Student-Expenses-Tracker**:
- **`users` to `budgets` (One-to-Many):** One student can set monthly budgets for tracking spending limits.
- **`users` to `expenses` (One-to-Many):** One student can record many expenses, while each expense belongs to one student.
- **`categories` to `expenses` (One-to-Many):** One category (such as food, transport, or education) can group many expense records.
![Entity Relationship Diagram](expense-sequence-diagram.png)

### 7. Sequence Diagram
The sequence diagram below illustrate how an IIUM student interacts with SportCourtHub when submitting a court booking through the Laravel Model-View-Controller (MVC) flow (Route -> Controller -> Model/Database -> Blade View).
![Sequence Diagram](sequence-diagram.png)

### 8. References
- Laravel. (2026). *Laravel documentation*. https://laravel.com/docs
- Otwell, T. (2026). *Laravel: The PHP framework for web artisans*. https://laravel.com


### 9. Mock-up Design
1. **Login Page**
   Allows students to sign in using their IIUM email and password before accessing their expense records.
   ![Login Mock-up](1-login.jpeg)

2. **Dashboard Summary**
   Displays monthly budget, total spent, and remaining balance at a glance.
   ![Dashboard Mock-up](2-dashboard.jpeg)

3. **Add Expense Form**
   Enables students to enter a title, choose a category, set the amount and date, and save a new expense.
   ![Add Expense Mock-up](3-add-expense.jpeg)

4. **My Expenses Management Page**
   Displays recorded expenses in a table with options to edit or delete entries.
   ![My Expenses Mock-up](4-my-expenses.jpeg)


### 10. Conclusion

In conclusion, the Student Personal Expense Tracker is proposed to help IIUM students manage their personal finances more effectively. The system will provide a convenient platform for recording, organising, and monitoring daily expenses through different categories.

By providing features such as expense management and monthly expense summaries, students will be able to understand their spending habits and keep track of their financial activities. Overall, this project aims to encourage better financial management practices among IIUM students through a simple and user-friendly web-based application.
