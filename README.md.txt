

```markdown
# 🍔 Foodie Frenzy - Full Stack Food Delivery Platform

![Project Banner](https://via.placeholder.com/1000x300?text=Foodie+Frenzy+Banner+Placeholder)

> **A robust, full-stack food delivery application built with the MERN stack.** > Seamlessly connects users with their favorite meals through a responsive UI, secure payments, and real-time order tracking.

---

## 🔗 Live Links
- **Source Code:** [https://github.com/ishaq019/Food-Delivery-Platform-Foodie-Frenzy-](https://github.com/ishaq019/Food-Delivery-Platform-Foodie-Frenzy-)
- **Live Demo:** [Insert Your Deployed Link Here if available]

---

## 🚀 Key Features

### User Panel
- **Authentication:** Secure Login/Signup functionality using JWT.
- **Browse & Search:** Filter food items by category or search by name.
- **Cart Management:** Add/Remove items, adjust quantities, and view total cost dynamically.
- **Secure Checkout:** Integrated **Stripe Payment Gateway** for secure transactions.
- **Order History:** View past orders and current order status (Processing, Out for Delivery, etc.).

### Admin Panel
- **Dashboard:** Overview of total orders, revenue, and product statistics.
- **Product Management:** Add, edit, or remove food items and update images.
- **Order Management:** Update order status (Processing -> Delivered) to keep users informed.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | React.js, Context API, React Router, Tailwind CSS |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose |
| **Authentication** | JWT (JSON Web Tokens), Bcrypt |
| **Payments** | Stripe API |
| **Assets** | FontAwesome, Google Fonts |

---

## ⚙️ Local Setup & Installation

Follow these steps to run the project locally on your machine.

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (Local or Atlas URI)

### 1. Clone the Repository
```bash
git clone [https://github.com/ishaq019/Food-Delivery-Platform-Foodie-Frenzy-](https://github.com/ishaq019/Food-Delivery-Platform-Foodie-Frenzy-)
cd Food-Delivery-Platform-Foodie-Frenzy-

```

### 2. Backend Setup

Navigate to the backend folder and install dependencies.

```bash
cd backend
npm install

```

**Create a `.env` file in the `backend` directory** and add the following variables:

```env
PORT=4000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
STRIPE_SECRET_KEY=your_stripe_secret_key

```

Start the backend server:

```bash
npm run server

```

### 3. Frontend Setup

Open a new terminal, navigate to the frontend folder, and install dependencies.

```bash
cd frontend
npm install

```

**Create a `.env` file in the `frontend` directory** (if required for Stripe public key):

```env
VITE_STRIPE_PUBLIC_KEY=your_stripe_publishable_key

```

Start the frontend application:

```bash
npm run dev

```

The app should now be running at `http://localhost:5173` (or your specified port).

---

## 📂 Project Structure

```bash
Foodie-Frenzy/
├── backend/            # Express & Node.js Server
│   ├── config/         # DB Connection
│   ├── controllers/    # Route Logic
│   ├── models/         # Mongoose Models
│   ├── routes/         # API Routes
│   └── server.js       # Entry Point
├── frontend/           # React Client
│   ├── src/
│   │   ├── assets/     # Images & Icons
│   │   ├── components/ # Reusable Components
│   │   ├── context/    # State Management
│   │   └── pages/      # App Views
│   └── main.jsx
└── README.md

```
