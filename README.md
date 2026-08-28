# Ecoleaf Website

# Project Name

A modern, production-ready **EcoLeaf Website** built with a decoupled architecture, featuring an interactive frontend, a robust API gateway, and a persistent database layer.

---

## 🚀 Architecture Overview 

This project is fully decoupled and split into three core layers:
1. **Frontend:** Single Page Application (SPA) focusing on an interactive, state-driven user experience.
2. **Backend:** RESTful API handling business logic, user authentication, and data routing.
3. **Database:** Persistent storage layer ensuring data integrity and fast retrieval.

---

## 🛠️ Tech Stack

### Frontend
* **React.js** – UI components & state management
* **CSS / Tailwind CSS** – Responsive styling
* **Axios** – HTTP client for API communication

### Backend
* **[e.g., Node.js & Express ]** – Server runtime & API framework
* **[e.g., JWT (JSON Web Tokens)]** – Secure user authentication

### Database
* **[e.g., PostgreSQL / MySQL]** – Data persistence 
* **[e.g., Mongoose / Prisma]** – ORM/ODM database mapper

---

## 📁 Project Structure

```text
├── backend/               # Server-side application logic
│   ├── config/            # Database and environmental configs
│   ├── controllers/       # HTTP request handlers
│   ├── models/            # Database schemas
│   ├── routes/            # API endpoints
│   └── server.js          # Entry point for backend
│
├── frontend/              # Client-side user interface
│   ├── public/            # Static assets
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Page views / routing targets
│   │   ├── App.js         # Core root component
│   │   └── index.js       # Frontend entry point
│
└── README.md              # Documentation
```

---

## ⚡ Getting Started

### Prerequisites
Ensure you have the following installed on your local machine:
* Node.js (v18+ recommended)
* npm or yarn
* **[e.g., PostgreSQL instance]** running locally or via cloud

### Environment Setup
Create a `.env` file inside the `backend` directory and add your configurations:
```env
PORT=5000
DATABASE_URL=your_database_connection_string
JWT_SECRET=your_super_secret_key
```

### Installation & Local Run

#### 1. Setup Backend
Open a separate terminal window and navigate to the backend directory:
```bash
cd backend
npm install
npm run dev # or npm start
```
*The server will run on `http://localhost:5000`*

#### 2. Setup Frontend
Open a new terminal window and navigate to the frontend directory:
```bash
cd frontend
npm install
npm start
```
*The development server will run on `http://localhost:3000`*

---

## 🔌 API Endpoints (Quick Reference)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| **GET** | `/api/items` | Fetch all entries | No |
| **POST** | `/api/items` | Create a new entry | Yes |
| **PUT** | `/api/items/:id` | Update an existing entry | Yes |
| **DELETE** | `/api/items/:id` | Delete an entry | Yes |

---

## 👥 Authors
* **RAJ PARAMANIK** - *Initial Work* - [@https://github.com/rajparamanik]
