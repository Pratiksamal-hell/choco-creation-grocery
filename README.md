# Choco Creation Grocery

Choco Creation Grocery is a full-stack grocery shopping web application with a responsive storefront, cart and checkout flow, user authentication, and basic order management.

## Features

- Browse grocery products by category
- Search products by name, category, or description
- Add items to a local shopping cart
- Place customer orders through checkout
- Register and log in users
- View orders from the admin page

## Tech Stack

- **Frontend:** HTML, Tailwind CSS, JavaScript
- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** JWT and bcrypt

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/Pratiksamal-hell/choco-creation-grocery.git
cd choco-creation-grocery
```

2. Install backend dependencies:

```bash
cd Backend
npm install
```

3. Create a `.env` file in the `Backend` folder:

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

4. Start the backend server:

```bash
node server.js
```

5. Open `index.html` in a browser to use the storefront.

## Project Structure

```text
choco-creation-grocery/
+-- Backend/
|   +-- models/
|   +-- routes/
|   +-- middleware/
|   +-- server.js
+-- Images/
+-- index.html
+-- cart.html
+-- checkout.html
+-- login.html
+-- register.html
+-- admin.html
```

## Repository

[GitHub Repository](https://github.com/Pratiksamal-hell/choco-creation-grocery)
