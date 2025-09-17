# Judging Management System 🎯

A **web-based application** built with **PHP, MySQL, HTML, CSS, and JavaScript** that simplifies the process of managing contestants, judges, criteria, and scoring in competitions.

---

## 🚀 Features
- ✅ Admin can add, edit, and delete **contestants**
- ✅ Manage **judges** and their login access
- ✅ Create and update **criteria** for judging
- ✅ Judges can log in and submit scores
- ✅ Automatic calculation of **results** and rankings
- ✅ Generate printable **score sheets & reports**
- ✅ Secure login & session management

---

## 🛠️ Tech Stack
- **Frontend:** HTML, CSS, Bootstrap, JavaScript  
- **Backend:** PHP  
- **Database:** MySQL  

---

## 📂 Project Structure
php-jms/
│── assets/ # Static assets (CSS, JS, images)
│── bootstrap/ # Bootstrap framework
│── css/ # Custom stylesheets
│── db/ # Database files
│── uploads/ # File uploads
│── add_contestant.php # Add contestant page
│── add_judge.php # Add judge page
│── add_criteria.php # Add judging criteria
│── judge_panel.php # Judge's dashboard
│── result_sheet.php # Final results
│── index.php # Homepage / Login
│── dbcon.php # Database connection
│── ...other PHP files

yaml
Copy code

---

## ⚙️ Installation & Setup
1. Clone this repository:
   ```bash
   git clone https://github.com/RakshaHB-22/Judging-Managment-System.git
Move the project folder to your web server root directory (e.g., htdocs for XAMPP).

Import the database from /db/ folder into phpMyAdmin.

Update database credentials in:

php
Copy code
dbcon.php
Start Apache & MySQL from XAMPP and open:

arduino
Copy code
http://localhost/php-jms
