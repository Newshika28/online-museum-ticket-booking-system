Online Museum Ticket Booking System
A full-stack museum ticket booking web application built with Python Flask and SQLite. It allows visitors to register, log in, explore the museum, book tickets, view booking history, and access ticket details with QR codes.

Features
User signup and login
Secure password hashing
Museum ticket booking
Visitor dashboard
Booking history
QR code generation for tickets
Ticket details page
Admin dashboard
SQLite database storage
Responsive web interface
Technology Stack
Python
Flask
SQLite
HTML
CSS
Jinja2
bcrypt
QR Code
python-dotenv
Project Structure
Online Museum Ticket/
|-- app.py
|-- db.py
|-- init_db.py
|-- insert_data.py
|-- requirements.txt
|-- museum.db
|-- static/
|   `-- images/
|       `-- qrcodes/
|-- templates/
|   |-- admin.html
|   |-- booking.html
|   |-- dashboard.html
|   |-- history.html
|   |-- home.html
|   |-- login.html
|   |-- signup.html
|   `-- ticket.html
`-- README.md
Pages
Page	Description
Home	Displays the museum homepage
Signup	Creates a visitor account
Login	Authenticates registered users
Dashboard	Displays available visitor options
Booking	Allows users to reserve museum tickets
Ticket	Shows ticket information and QR code
History	Shows previous bookings
Admin	Displays administrative booking information
Installation
1. Clone the Repository
git clone https://github.com/Newshika28/online-museum-ticket-booking-system.git
cd online-museum-ticket-booking-system
2. Create a Virtual Environment
For Windows:
python -m venv venv
venv\Scripts\activate

For macOS/Linux:
python3 -m venv venv
source venv/bin/activate
3. Install Dependencies
pip install -r requirements.txt
If dependencies are missing, install them manually:
pip install flask flask-session bcrypt python-dotenv qrcode[pil]

Database Setup
Initialize the database:
python init_db.py

Add sample museum data:
python insert_data.py

Running the Application
Start the Flask server:
python app.py
Open a browser and visit:
http://127.0.0.1:5000

Usage
Open the application in a browser.
Create an account using the signup page.
Log in with your credentials.
Open the booking page.
Enter the required visitor and booking details.
Confirm the booking.
View your generated ticket and QR code.
Open the history page to view previous bookings.
Environment Configuration
Add the following variables to a .env file when required:
SECRET_KEY=change-this-secret-key
DATABASE=museum.db
Do not commit real credentials or private keys to GitHub.

QR Code Storage
Generated QR code images are saved in:
static/images/qrcodes/

Database Tables
The application uses SQLite tables for:

Users
Museum visits
Tickets
Bookings
The database is initialized and populated using init_db.py and insert_data.py.

Final Result
The completed application provides:

A working visitor registration and login system
A Flask-based museum booking workflow
Secure password storage
A SQLite-backed booking database
Ticket details with a unique QR code
A booking history screen
A dashboard for visitor navigation
An admin interface for viewing application records
A complete GitHub-ready Python project structure
Future Improvements
Payment gateway integration
Email ticket delivery
Ticket cancellation
PDF ticket downloads
Admin booking management
Password reset
Advanced reporting
User profile management
Cloud database support
Automated tests
Docker deployment
Security Notes
Change the Flask secret key before deployment
Do not expose database files publicly
Use HTTPS in production
Add CSRF protection for deployed forms
Set debug mode to False in production
Keep dependencies updated
Author
Newshika

Repository
https://github.com/Newshika28/online-museum-ticket-booking-system.git

License
This project is available for educational and demonstration purposes.



