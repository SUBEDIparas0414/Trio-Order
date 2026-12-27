# Trio-Order

A full-stack food ordering system. Customers browse the menu, fill a cart and place orders, while admins manage the menu, orders, offers and users from a separate panel.

## Features

**Customers**
- Sign up with email verification and log in with JWT
- Browse the menu by category, manage a cart and check out
- Pay by cash on delivery or online with Stripe

**Admins**
- Admin accounts need owner approval and email verification
- Add and remove menu items, and manage special offers
- Track orders and update their status
- View sales statistics, users and contact queries

**Recommendations**
- Suggests items based on what is in the cart and past orders
- Uses the Apriori algorithm, written from scratch without a machine learning library

## Built with

| Part | Tools |
|---|---|
| Customer site | React, Vite, Tailwind CSS |
| Admin panel | React, Vite, Tailwind CSS, Framer Motion |
| Backend | Node.js, Express, MongoDB, Mongoose |
| Services | JWT, bcrypt, Stripe, Nodemailer, Multer |

## Project structure

- `backend`: REST API (port 4000)
- `admin`: admin panel
- Customer site: [food--app](https://github.com/SUBEDIparas0414/food--app)

## Run it locally

You need Node.js and a MongoDB database.

**1. Backend:** create `backend/.env` with your own values:

```env
MONGODB_URI=
JWT_SECRET=
STRIPE_SECRET_KEY=
FRONTEND_URL=http://localhost:5173
EMAIL_USER=
EMAIL_PASSWORD=
```

```bash
cd backend
npm install
npm start
```

**2. Customer site:** in a second terminal, start this first so it gets port 5173:

```bash
git clone https://github.com/SUBEDIparas0414/food--app.git
cd food--app
npm install
npm run dev
```

**3. Admin panel:** in a third terminal, from the Trio-Order folder:

```bash
cd admin
npm install
npm run dev -- --port 5174
```

## More documentation

- [How the recommendations work](backend/RECOMMENDATION_SYSTEM_README.md)
- [Product requirements](PRODUCT_REQUIREMENTS_DOCUMENT.md)

## Author

Parash Subedi, [GitHub](https://github.com/SUBEDIparas0414)
