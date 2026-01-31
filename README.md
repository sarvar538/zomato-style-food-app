# Foodify - Premium Food Delivery Website

A modern, premium frontend-only food delivery website inspired by Zomato's landing page UI. Built with React.js and Tailwind CSS.

## 🚀 Features

- **Responsive Design**: Fully responsive layout that works on mobile, tablet, and desktop
- **Food Categories**: Browse food by categories (Pizza, Burger, Sandwich, Biryani, Chinese, Desserts)
- **Food Items Listing**: Grid-based listing with ratings, prices, and discounts
- **Shopping Cart**: Add items, manage quantities, and view totals
- **Discount System**: Visual discount badges and savings calculations
- **User Authentication**: Login/Signup with localStorage (frontend-only)
- **Order Management**: Complete checkout flow and order history
- **Toast Notifications**: Beautiful toast notifications for user actions
- **Smooth Animations**: Hover effects, transitions, and animations throughout

## 🛠️ Tech Stack

- **React.js** - UI framework
- **React Router** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Vite** - Build tool and dev server

## 📦 Installation

1. Clone the repository or navigate to the project directory
2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and visit `http://localhost:5173`

## 🏗️ Project Structure

```
food-web/
├── src/
│   ├── components/       # Reusable components
│   │   ├── Navbar.jsx
│   │   └── Toast.jsx
│   ├── context/          # React Context providers
│   │   ├── AuthContext.jsx
│   │   ├── CartContext.jsx
│   │   └── ToastContext.jsx
│   ├── data/             # Static data
│   │   └── foodData.js
│   ├── pages/            # Page components
│   │   ├── Home.jsx
│   │   ├── FoodItems.jsx
│   │   ├── Cart.jsx
│   │   ├── Login.jsx
│   │   ├── Signup.jsx
│   │   ├── Checkout.jsx
│   │   ├── OrderSuccess.jsx
│   │   └── OrderHistory.jsx
│   ├── App.jsx           # Main app component
│   ├── main.jsx          # Entry point
│   └── index.css         # Global styles
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
└── postcss.config.js
```

## 🎨 Key Features Explained

### Frontend-Only Architecture
- All data is stored in browser localStorage
- No backend, no APIs, no database
- Perfect for portfolio and demo purposes

### Cart System
- Add/remove items
- Increase/decrease quantities
- Real-time price calculations
- Discount calculations
- Persistent cart (localStorage)

### Authentication
- Login/Signup pages
- User state management
- Protected routes (cart, checkout, orders)
- Logout functionality

### Order Flow
1. Browse food items
2. Add to cart
3. View cart and manage items
4. Proceed to checkout
5. Fill delivery details
6. Place order
7. View order success
8. Check order history

## 🎯 Design Philosophy

- **Zomato-inspired**: 90-95% match in terms of layout, spacing, typography, and card design
- **Original Branding**: No Zomato logos, names, or text
- **Premium Feel**: Modern UI with smooth animations and transitions
- **User Experience**: Intuitive navigation and clear visual feedback

## 📱 Responsive Breakpoints

- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## 🚀 Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## 📝 Notes

- This is a **frontend-only** application
- All data persists in browser localStorage
- No real payment processing
- Perfect for portfolio, demo, or learning purposes

## 🎉 Enjoy!

Start the dev server and explore the beautiful food delivery experience!
