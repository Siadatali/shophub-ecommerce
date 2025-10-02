# 🛍️ ShopHub

ShopHub is a fully functional **ecommerce website** built with **React + Vite**, designed to showcase strong front-end development skills. It features a clean, modern UI, responsive layout, and interactive functionality including a shopping cart and checkout flow.

---

# Live Preview

View on vercel: [https://shophub-ecommerce-azure.vercel.app/]

## ✨ Features

- 🏠 **Home Page** with hero banner, categories, and featured products
- 📦 **Products Page** with filtering, sorting, and search
- 🛒 **Cart Page** with add/remove/quantity controls
- 📄 **Product Detail Pages** with descriptions, images, ratings, and add-to-cart
- 💳 **Checkout Page** with form and order summary
- 📱 **Responsive Design** (mobile + desktop)
- 🔄 **Cart persistence** with LocalStorage
- 🎨 Smooth hover effects, transitions, and a clean indigo/coral color scheme
- ⚛️ **React Context API** for global cart state management
- 🌐 **FakeStore API** integration for real product data

---

## 🛠️ Tech Stack

- **React (Vite)**
- **React Router** for navigation
- **React Context API** for state management
- **TailwindCSS** for styling
- **FakeStore API** for products

---

## 🚀 Getting Started

### Clone the repo

```bash
git clone https://github.com/your-username/shophub.git
cd shophub
```

### Install dependencies

```bash
npm install
```

### Run locally

```bash
npm run dev
```

### Build for production

```bash
npm run build
```

---

## 📂 Project Structure

```
shophub/
├── public/        # static assets
├── src/
│   ├── components/  # reusable UI components
│   ├── context/     # Cart Context API
│   ├── pages/       # Home, Products, Cart, Checkout
│   ├── App.jsx      # main app
│   └── main.jsx     # entry point
└── vite.config.js
```

---

## 🎯 Future Enhancements

- Wishlist / Favorites
- Product reviews & ratings
- User authentication (login/signup)
- Order history & shipping options
- Payment gateway integration (Stripe/PayPal mock)
