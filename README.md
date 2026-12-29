# E-Commerce Website with Google Login

A full-stack e-commerce web application built using the MERN stack. The platform provides product management, user authentication with Google Login, order management, and an admin panel for managing the application.

## Features

### User Features
- **Google Authentication:** Sign in using Google.
- **User Authentication:** User registration and login.
- **Product Browsing:** Explore available products.
- **Product Management:** View product information and details.
- **Order Management:** Place and manage orders.
- **User Profile:** Manage user account information.

### Admin Features
- Admin authentication.
- Manage products.
- View and manage users.
- Manage customer orders.
- Upload and manage product images.

## Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS3 |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | Google OAuth, JWT |
| Styling | Tailwind CSS |
| HTTP Client | Axios |
| Tools | Git, GitHub, VS Code |

## Project Structure

```text
E-commerce-with-google-login/
│
├── backend/
│   ├── database/
│   ├── Routes/
│   ├── models/
│   ├── Upload/
│   ├── Server.js
│   └── package.json
│
├── forntend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── docker-compose.yml
├── tailwind.config.js
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Ayush-Dai/E-commerce-with-google-login.git
```

### 2. Navigate to the project directory

```bash
cd E-commerce-with-google-login
```

### 3. Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory and configure the required environment variables.

```env
PORT=5000
MONGO_URL=your_mongodb_connection_string
```

Add any additional Google authentication and JWT configuration required by the backend.

Start the backend server:

```bash
npm run dev
```

### 4. Setup Frontend

Open another terminal:

```bash
cd forntend
npm install
npm run dev
```

The frontend runs on:

```text
http://localhost:5173
```

## Google Authentication

The application integrates Google authentication to provide users with a convenient way to sign in using their Google accounts.

## Author

**Ayush Bishwakarma**

Full-Stack Web Developer

- GitHub: [@Ayush-Dai](https://github.com/Ayush-Dai)
- Email: aayushlamgade63@gmail.com

---

If you find this project useful, consider giving it a ⭐!
