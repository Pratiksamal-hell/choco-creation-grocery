# Choco Creation Grocery

Choco Creation Grocery is a modern full-stack grocery shopping platform designed to deliver a smooth and responsive online shopping experience. The application combines a clean frontend interface with a secure backend architecture, enabling users to browse products, manage carts, authenticate accounts, and place orders seamlessly.

The project also integrates AI-powered enhancements and API-driven functionality to improve scalability, automation, and user experience.

---

##  Features

###  Customer Features

* Browse grocery products by category
* Search products by name, category, or description
* Add and manage items in the shopping cart
* Secure checkout and order placement
* User registration and login authentication
* Responsive UI optimized for desktop and mobile

###  Authentication & Security

* JWT-based authentication
* Password hashing using bcrypt
* Protected routes and secure user sessions

###  Admin Features

* View and manage customer orders
* Basic order tracking and management dashboard

###  AI & Smart Integrations

* AI-ready architecture for personalized recommendations
* API-driven backend for future AI chatbot and smart search integration
* Scalable structure for integrating OpenAI, Gemini, or OpenRouter APIs
* Intelligent product filtering and dynamic search capabilities

---

##  Tech Stack

### Frontend

* HTML5
* Tailwind CSS
* JavaScript

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication

* JWT (JSON Web Tokens)
* bcrypt

### APIs & Integrations

* REST API Architecture
* AI API Integration Ready (OpenAI / OpenRouter)
* MongoDB Atlas Cloud Database

---

##  Project Structure

```bash
choco-creation-grocery/
│
├── Backend/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── controllers/
│   ├── config/
│   └── server.js
│
├── Images/
│
├── index.html
├── cart.html
├── checkout.html
├── login.html
├── register.html
├── admin.html
│
└── README.md
```

---

##  Getting Started

### 1️ Clone the Repository

```bash
git clone https://github.com/Pratiksamal-hell/choco-creation-grocery.git
cd choco-creation-grocery
```

### 2️ Install Backend Dependencies

```bash
cd Backend
npm install
```

### 3️ Configure Environment Variables

Create a `.env` file inside the `Backend` directory:

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
JWT_SECRET=your_secret_key
```

---

##  Run the Application

### Start Backend Server

```bash
node server.js
```

### Start Frontend

Open `index.html` in your browser or use Live Server in VS Code.

---

##  API Architecture

The backend follows a RESTful API structure for:

* User Authentication
* Product Management
* Cart Operations
* Order Processing
* Admin Order Access

This modular API architecture allows easy integration with:

* AI recommendation systems
* Payment gateways
* Cloud storage services
* Third-party grocery APIs

---

##  Future Enhancements

* AI-based grocery recommendations
* Smart chatbot assistant
* Online payment integration
* Real-time order tracking
* Inventory management system
* Admin analytics dashboard
* Progressive Web App (PWA) support

---

##  Developer

Developed by **Pratik Kumar Samal**

GitHub: [Pratik Samal GitHub](https://github.com/Pratiksamal-hell?utm_source=chatgpt.com)
