# 🛍️ ShopEase – E-Commerce Storefront (React)

A responsive online store front end built with **React, React Router and the Context API**. Products come live from the free [Fake Store API](https://fakestoreapi.com). Users can browse, search, filter, sort, save favourites, manage a cart and place a (demo) order.

**Milestone Project 2** · Module 4 (components, props, state, hooks, routing)

🔗 **Live demo:** `ADD YOUR VERCEL / NETLIFY LINK HERE`
📦 **Repository:** `ADD YOUR GITHUB LINK HERE`

---

## 📸 Screenshots

| Desktop | Mobile |
|---|---|
| ![Desktop home](screenshots/desktop-home.png) | ![Mobile home](screenshots/mobile-home.png) |
| ![Product details](screenshots/desktop-details.png) | ![Cart](screenshots/mobile-cart.png) |

> Take the screenshots from the running app and save them in a `screenshots/` folder with the names above.

---

## ✨ Features

### Core
- **Product listing** – cards with image, title, price (₹) and star rating, fetched from the API
- **Loading and error states** – skeleton cards while loading, a friendly message with a **Try again** button on failure
- **Product details page** (`/product/:id`) – full description, image, category and rating
- **Add to cart** from cards and from the details page
- **Cart page** – image, title, price, quantity (＋ / −), remove, item total and **grand total**
- **Cart badge** in the navbar with the live item count
- **Routing** – Home, Product Details, Cart, Checkout, Order Success, Wishlist and a **404 page**
- **Responsive layout** – mobile, tablet and desktop

### Should have
- **Category filter** using the `/products/categories` endpoint
- **Search** by title (debounced)
- **Sort** by price (low → high, high → low) and by rating
- **Cart persistence** – the cart survives a page refresh (`localStorage`)
- **Empty cart state** with a **Continue Shopping** link

### Bonus
- ❤️ **Wishlist** (saved in `localStorage`)
- 🧾 **Checkout form** with validation + order success page
- 🪝 **Custom hooks** – `useFetch`, `useDebounce`, `useLocalStorage`, `useDocumentTitle`
- 📄 **Pagination** (8 products per page)
- 🌙 **Dark mode** (remembers your choice, respects system setting)

### Extra polish
- Price range slider and minimum-rating filter
- Filters are stored in the URL, so the Back button keeps your results
- Coupon codes (`SAVE10`, `WELCOME5`), 18% GST and free shipping above ₹1,999
- Toast notifications with a **View cart** shortcut
- Breadcrumbs, related products and hover-zoom on product images
- Lazy-loaded images, code-split routes (`React.lazy` + `Suspense`)
- Page title updates on every route, scroll to top on navigation
- Accessible: semantic HTML, labelled inputs, focus styles, skip link, reduced-motion support

---

## 🛠️ Tech Stack

- **React 18** (functional components + hooks only)
- **React Router v6**
- **Context API** + `useReducer` for the cart, wishlist, theme and toasts
- **Vite** for development and build
- Plain **CSS** (CSS variables, Flexbox, Grid, media queries). No UI library.
- Fake Store API with the browser `fetch` API

---

## 🚀 Setup

```bash
# 1. Clone
git clone https://github.com/YOUR-USERNAME/shopease-storefront.git
cd shopease-storefront

# 2. Install
npm install

# 3. Run in development
npm run dev          # opens http://localhost:5173

# 4. Production build (optional)
npm run build
npm run preview
```

Requires Node.js 18 or newer. No API key or `.env` file is needed.

## 🌐 Deployment

**Vercel:** import the GitHub repo → framework preset *Vite* → Deploy. (`vercel.json` already handles page refreshes on routes like `/cart`.)

**Netlify:** build command `npm run build`, publish directory `dist`. (`public/_redirects` handles routing.)

---

## 📁 Project Structure

```
src/
├── api/            storeApi.js            (base URL, endpoints, request helper)
├── components/     Navbar, ProductCard, Filters, CartItem, OrderSummary, ...
├── context/        CartContext, WishlistContext, ThemeContext, ToastContext
├── hooks/          useFetch, useDebounce, useLocalStorage, useDocumentTitle
├── pages/          Home, ProductDetails, Cart, Checkout, OrderSuccess, Wishlist, NotFound
├── styles/         base.css, components.css, pages.css
├── utils/          cart totals, formatting, sorting, validation, storage
├── App.jsx         routes
└── main.jsx        providers + entry
```

## 💱 A note on prices

The Fake Store API returns prices in US dollars. The app shows rupees using a fixed demo rate (`USD_TO_INR = 85` in `src/utils/format.js`) so totals are predictable. Write operations on the API are simulated, so the cart lives in React state and `localStorage`, as the project brief requires.

## 🤖 AI Usage Note

> **Edit this section honestly before submitting.**

AI (Claude) was used for: *feature ideas, the initial folder structure and code, and explanations of React concepts*.
I have read, run and tested the code and I can explain every component, hook and context in the viva.

Things I changed or wrote myself: *(list them here, e.g. colours, component names, extra features, bug fixes)*

## 📌 Future Improvements

- User accounts and order history
- Real payment gateway
- Product reviews
- Unit tests with Vitest and React Testing Library

---

Made as part of the Full Stack Development course.
