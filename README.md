# 🏛️ Online Museum Ticket Booking System

A full-stack web-based museum ticket booking application developed using **Python Flask and SQLite**. The application allows visitors to register, log in, explore museum information, book tickets, view their booking history, and access digital tickets with unique QR codes.

The main objective of this project is to simplify the museum ticket booking process by providing a user-friendly online platform with secure authentication and efficient booking management.

---

## ✨ Features

- **User Registration:** Allows new visitors to create an account.
- **User Login:** Authenticates registered users securely.
- **Password Hashing:** Protects user passwords using bcrypt.
- **Museum Ticket Booking:** Enables visitors to reserve museum tickets online.
- **Visitor Dashboard:** Provides easy access to booking features.
- **Booking History:** Allows users to view their previous bookings.
- **QR Code Generation:** Generates QR codes for individual tickets.
- **Ticket Details:** Displays booking information and generated QR codes.
- **Admin Dashboard:** Provides an interface to view booking information.
- **Database Management:** Stores user, ticket, and booking information using SQLite.
- **Responsive Interface:** Provides a user-friendly web interface.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| SQLite | Database management |
| HTML | Web page structure |
| CSS | User interface styling |
| Jinja2 | Dynamic HTML templating |
| bcrypt | Password hashing |
| QR Code | Digital ticket generation |
| python-dotenv | Environment variable management |

---

## 📂 Project Structure

```text
Online Museum Ticket/
│
├── app.py
├── db.py
├── init_db.py
├── insert_data.py
├── requirements.txt
├── museum.db
│
├── static/
│   └── images/
│       └── qrcodes/
│
├── templates/
│   ├── admin.html
│   ├── booking.html
│   ├── dashboard.html
│   ├── history.html
│   ├── home.html
│   ├── login.html
│   ├── signup.html
│   └── ticket.html
│
└── README.md
```

---

## 📄 Application Pages

| Page | Description |
|---|---|
| Home | Displays the museum homepage and information. |
| Signup | Allows new visitors to create an account. |
| Login | Authenticates registered users. |
| Dashboard | Displays available visitor options. |
| Booking | Allows visitors to reserve museum tickets. |
| Ticket | Displays ticket information and its QR code. |
| History | Displays the visitor's previous bookings. |
| Admin | Provides access to administrative booking information. |

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Newshika28/online-museum-ticket-booking-system.git
```

Navigate to the project directory:

```bash
cd online-museum-ticket-booking-system
```

### 2. Create a Virtual Environment

**For Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**For macOS/Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

If any dependencies are missing, install them manually:

```bash
pip install flask flask-session bcrypt python-dotenv qrcode[pil]
```

---

## 🗄️ Database Setup

The application uses SQLite to store user accounts, museum visits, tickets, and booking information.

### Initialize the Database

Run the following command:

```bash
python init_db.py
```

### Insert Sample Museum Data

```bash
python insert_data.py
```

These scripts initialize the database and populate it with sample museum information.

### Database Tables

The application uses the following tables:

- **Users:** Stores visitor account information.
- **Museum Visits:** Stores museum visit information.
- **Tickets:** Stores ticket-related details.
- **Bookings:** Stores visitor booking records.

---

## 🚀 Running the Application

Start the Flask development server:

```bash
python app.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000
```

The museum ticket booking application will be available locally.

---

## 👩‍💻 Application Usage

1. Open the application in your browser.
2. Register as a new visitor using the signup page.
3. Log in using your registered credentials.
4. Navigate to the booking page.
5. Enter the required visitor and booking details.
6. Confirm the ticket booking.
7. View the generated ticket and its QR code.
8. Visit the booking history page to view previous bookings.

---

## 🔐 Environment Configuration

Create a `.env` file in the project root directory when environment variables are required.

Example:

```env
SECRET_KEY=change-this-secret-key
DATABASE=museum.db
```

**Important:** Replace the example secret key with a strong, randomly generated secret before deployment. Never commit real credentials or private keys to GitHub.

---

## 📱 QR Code Storage

The application generates QR code images for digital tickets.

Generated QR code images are stored in:

```text
static/images/qrcodes/
```

Each generated QR code is associated with its respective ticket.

---

## 🎯 Final Result

The completed application provides:

- A working visitor registration and login system.
- A Flask-based museum ticket booking workflow.
- Secure password storage using bcrypt.
- SQLite-backed booking and user information.
- Digital tickets with unique QR codes.
- A booking history interface.
- A visitor dashboard for easy navigation.
- An admin interface for viewing application records.

The project demonstrates the practical implementation of full-stack web development, database integration, authentication, and QR code generation.

---

## 🔮 Future Improvements

The following features can be considered for future development:

- Online payment gateway integration.
- Email ticket delivery.
- Ticket cancellation functionality.
- PDF ticket downloads.
- Advanced admin booking management.
- Password reset functionality.
- Advanced booking reports and analytics.
- User profile management.
- Cloud database integration.
- Automated testing.
- Docker-based deployment.

---

## 🛡️ Security Considerations

- Use a strong Flask secret key.
- Never expose database files publicly.
- Use HTTPS in production.
- Implement CSRF protection for deployed forms.
- Disable Flask debug mode in production.
- Keep project dependencies updated.
- Never upload passwords, API keys, or private credentials to GitHub.

---

## 👩‍💻 Author

**Newshika S K**

B.Tech – Artificial Intelligence and Data Science

Kumaraguru College of Technology

---

## 🔗 Repository

[Online Museum Ticket Booking System – GitHub](https://github.com/Newshika28/online-museum-ticket-booking-system)

---

## 📜 License

This project is available for educational and demonstration purposes.
