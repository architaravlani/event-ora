🎟️ Eventora — Event Management & Booking Platform

## 🌐 Live Demo

[Visit Eventora](https://event-ora-zeta.vercel.app/)

**Discover. Experience. Celebrate.**

Eventora is a full-stack event management and ticket-booking platform designed to make discovering, managing, and booking events seamless. It provides users with an intuitive interface to explore events, view event details, and manage their bookings, while administrators can efficiently create, update, and manage events and bookings.

## 📸 Application Preview

### 🏠 Homepage
![Eventora Homepage](screenshots/homepage.png)

### 🎟️ Events Listing
![Event Listing](screenshots/events.png)

### ⚙️ Admin Dashboard
![Admin Dashboard](screenshots/admin-dashboard.png)
## ✨ Features

### 👤 User Features
- **User Authentication** – Secure registration and login.
- **Explore Events** – Browse available events across different categories.
- **Event Details** – View event descriptions, dates, venues, and ticket pricing.
- **Ticket Booking** – Book tickets with multiple ticket categories.
- **My Bookings** – View and manage personal bookings.
- **Interactive UI** – Modern, responsive interface with a Midnight Theme.

### 🛠️ Admin Features
- **Event Management** – Create, update, and delete events.
- **Booking Management** – Manage and monitor user bookings.
- **Featured Events** – Highlight selected events.
- **Event Image Management** – Upload and update event posters.
- **Deleted Events Management** – Restore or permanently delete removed events.
- **Admin Authentication** – Protected administrative operations.

## 💻 Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | CSS3 |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT / Authentication Middleware |
| File Uploads | Multer |
| Deployment | Vercel (Frontend) |

## 📁 Project Structure

```text
eventora/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── package.json
│   └── index.html
│
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── index.js
│   └── package.json
│
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/architaravlani/event-ora.git
cd event-ora
```

### 2. Setup the Frontend

```bash
cd client
npm install
npm run dev
```

### 3. Setup the Backend

Open another terminal:

```bash
cd server
npm install
node index.js
```

### 4. Environment Variables

Create a `.env` file inside the `server` directory and configure your database connection, authentication secret, and other required environment variables.

Example:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Make sure to use the actual variable names expected by your backend configuration. Never commit credentials or secret keys to GitHub.

## 🎨 UI & Design

Eventora features a modern **Midnight Theme**, designed with:

- Dark backgrounds and elegant panels.
- Violet and blue accent colors.
- Clean typography and intuitive navigation.
- Responsive layouts and interactive components.

## 🚀 Deployment

- **Frontend:** Deployed using Vercel.
- **Backend:** Requires a Node.js-compatible hosting platform.
- **Database:** MongoDB.

## 🔮 Future Enhancements

- Online payment gateway integration.
- QR-based digital event tickets.
- Email booking confirmations.
- Advanced event filtering and recommendations.
- Real-time booking notifications.

## 👩‍💻 Developer

**Archita Ravlani**

GitHub: [@architaravlani](https://github.com/architaravlani)

---

⭐ If you find Eventora interesting, consider giving this repository a star!

**Eventora — Making Every Event an Experience.**