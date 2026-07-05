# 🏥 Hospital Appointment API

A RESTful API built with **Express.js** that allows you to manage hospital appointments. The API supports full **CRUD** operations for creating, reading, updating, and deleting appointments.

---

# ✨ Features

- Create new appointments
- Retrieve all appointments
- Retrieve appointments by doctor
- Retrieve appointment details
- Update existing appointments
- Delete appointments
- RESTful API architecture
- MVC project structure

---

# 📌 API Endpoints

### Get All Appointments

```http
GET /api/appointments
```

### Get Appointments by Doctor

```http
GET /api/appointments/doctor/:doctorName
```

### Get Appointment by ID

```http
GET /api/appointments/:id
```

### Create an Appointment

```http
POST /api/appointments
```

### Update an Appointment

```http
PATCH /api/appointments/:id
```

### Delete an Appointment

```http
DELETE /api/appointments/:id
```

---

# 🛠️ Technologies

- Node.js
- Express.js
- Nodemon

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/elifbk/randevu-api-express.git
```

Navigate to the project directory:

```bash
cd randevu-api-express
```

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm start
```

---

# 📁 Project Structure

```text
hospital-appointment-api/
│
├── controllers/      # Business logic (CRUD operations)
├── routes/           # API routes
├── data/             # JSON data storage
├── middleware/       # Custom middleware
├── server.js         # Application entry point
├── package.json
└── README.md
```

---

# 🚀 Available Scripts

```bash
npm start
```

Starts the server with Nodemon for automatic reload during development.
