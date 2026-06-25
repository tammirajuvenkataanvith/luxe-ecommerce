# LUXE - Premium E-Commerce Shopping Cart Platform

A modern, production-ready e-commerce platform built with React, Context API, React Router, Tailwind CSS, and Framer Motion. Demonstrates professional-grade web development concepts while maintaining clean, modular component architecture.

![React](https://img.shields.io/badge/React-18.2-61dafb?style=flat-square&logo=react)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.3-06b6d4?style=flat-square&logo=tailwindcss)
![Vite](https://img.shields.io/badge/Vite-4.3-646cff?style=flat-square&logo=vite)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## 🌟 Features

### Core Functionality
- ✅ **Context API State Management** - Cart, User, Wishlist, Theme with zero prop drilling
- ✅ **Dynamic Routing** - React Router with multiple pages
- ✅ **Real API Integration** - FakeStoreAPI for product data
- ✅ **LocalStorage Persistence** - Cart, wishlist, user data, theme preference
- ✅ **Dark/Light Mode** - Theme switching with smooth animations
- ✅ **Responsive Design** - Mobile-first, works on all devices
- ✅ **Search & Filter** - Find products by name, category, price, rating
- ✅ **Shopping Cart** - Add, remove, update quantities, auto-calculate totals
- ✅ **Wishlist** - Save favorite products, move to cart
- ✅ **User Authentication** - Demo login with profile
- ✅ **Smooth Animations** - Framer Motion page transitions and micro-interactions
- ✅ **Premium UI/UX** - Inspired by Outcrowd, Cuberto design principles

### Technical Excellence
- 🎨 Professional, premium design system
- 📦 Modular component architecture
- 🔧 Easy to customize and extend
- 📱 Fully responsive and accessible
- ⚡ Performance optimized
- 🎬 Smooth animations and transitions
- 🌗 Complete dark mode support
- 💾 Data persistence with localStorage

## 📁 Project Structure

```
luxe-ecommerce/
├── src/
│   ├── contexts/
│   │   ├── ThemeContext.jsx       # Dark/Light mode
│   │   ├── CartContext.jsx        # Shopping cart
│   │   ├── UserContext.jsx        # Authentication
│   │   └── WishlistContext.jsx    # Saved products
│   │
│   ├── components/
│   │   ├── Button.jsx             # Reusable button (3 variants)
│   │   ├── ProductCard.jsx        # Product display card
│   │   ├── Navbar.jsx             # Navigation bar
│   │   └── Footer.jsx             # Footer section
│   │
│   ├── pages/
│   │   ├── HomePage.jsx           # Home with hero & featured
│   │   ├── ProductsPage.jsx       # Products with filters
│   │   ├── CartPage.jsx           # Shopping cart
│   │   ├── WishlistPage.jsx       # Saved products
│   │   ├── LoginPage.jsx          # User login
│   │   └── ProfilePage.jsx        # User profile & stats
│   │
│   ├── App.jsx                    # Main app with routing
│   ├── main.jsx                   # React entry point
│   ├── index.css                  # Global styles
│   └── index.html                 # HTML template
│
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Node.js 14+ and npm

### Installation

1. **Clone or download the project**
```bash
cd luxe-ecommerce
```

2. **Install dependencies**
```bash
npm install
```

3. **Start development server**
```bash
npm run dev
```

4. **Open in browser**
```
http://localhost:5173
```

## 📝 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## 🎨 Component Documentation

### Contexts (State Management)

#### `useTheme()`
```jsx
import { useTheme } from './contexts/ThemeContext';

export function MyComponent() {
  const { isDark, toggleTheme } = useTheme();
  
  return (
    <button onClick={toggleTheme}>
      {isDark ? 'Light Mode' : 'Dark Mode'}
    </button>
  );
}
```

#### `useCart()`
```jsx
import { useCart } from './contexts/CartContext';

export function MyComponent() {
  const { cartItems, addToCart, removeFromCart, updateQuantity, total } = useCart();
  
  return (
    <>
      <button onClick={() => addToCart(product)}>Add to Cart</button>
      <p>Total: ${total.toFixed(2)}</p>
    </>
  );
}
```

#### `useUser()`
```jsx
import { useUser } from './contexts/UserContext';

export function MyComponent() {
  const { user, login, logout } = useUser();
  
  return user ? <p>Welcome {user.name}</p> : <p>Please login</p>;
}
```

#### `useWishlist()`
```jsx
import { useWishlist } from './contexts/WishlistContext';

export function MyComponent() {
  const { wishlist, addToWishlist, removeFromWishlist, isInWishlist } = useWishlist();
  
  return (
    <button onClick={() => addToWishlist(product)}>
      {isInWishlist(product.id) ? '♥' : '🤍'}
    </button>
  );
}
```

### Components

#### `Button` Component
```jsx
import { Button } from './components/Button';

// Primary button (default)
<Button>Click Me</Button>

// Secondary button
<Button variant="secondary">Secondary</Button>

// Outline button
<Button variant="outline">Outline</Button>

// Custom className
<Button className="w-full">Full Width</Button>
```

#### `ProductCard` Component
```jsx
import { ProductCard } from './components/ProductCard';

<ProductCard product={productObject} />
```

## 🎯 Features Walkthrough

### Home Page
- Stunning hero section with animated background orbs
- Featured products grid
- Statistics section
- Smooth scroll animations

### Products Page
- **Search**: Real-time product filtering
- **Categories**: Filter by product category
- **Sorting**: Sort by price (low/high) or rating
- **Grid Layout**: Responsive 4-column grid

### Shopping Cart
- Add/remove items
- Adjust quantities with +/- buttons
- Real-time total calculation
- Order summary with shipping info
- Clear cart option
- Persistent storage

### Wishlist
- Save products for later
- Move items to cart
- Remove from wishlist
- Empty state with CTA

### User Profile
- Display account information
- Shopping summary (cart count, total, wishlist count)
- Quick links to cart and wishlist
- Authentication required (redirects if not logged in)

### Dark/Light Mode
- Toggle with button in navbar
- Smooth animated transitions
- Full theme support across all components
- Preference saved to localStorage

## 🔧 Customization

### Change Colors
Edit `tailwind.config.js`:
```javascript
theme: {
  extend: {
    colors: {
      primary: '#0ea5e9',
      secondary: '#06b6d4',
    }
  }
}
```

### Add New Pages
1. Create component in `src/pages/`
2. Import in `App.jsx`
3. Add Route in Router

```jsx
// In App.jsx
import { NewPage } from './pages/NewPage';

<Routes>
  <Route path="/new-page" element={<NewPage />} />
</Routes>
```

### Modify Animations
Edit framer-motion props in components:
```jsx
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.8, delay: 0.2 }}
>
  Content
</motion.div>
```

## 📊 State Management Flow

```
App
├── ThemeProvider
│   └── isDark, toggleTheme
│
├── CartProvider
│   └── cartItems, addToCart, removeFromCart, updateQuantity, total
│
├── UserProvider
│   └── user, login, logout
│
└── WishlistProvider
    └── wishlist, addToWishlist, removeFromWishlist, isInWishlist
```

All contexts are accessible anywhere in the component tree using their respective hooks.

## 🌐 API Integration

Uses **FakeStoreAPI** for product data:
```
https://fakestoreapi.com/products
```

Fetch products in any page:
```jsx
import axios from 'axios';

useEffect(() => {
  axios.get('https://fakestoreapi.com/products').then((res) => {
    setProducts(res.data);
  });
}, []);
```

## 💾 LocalStorage Keys

- `theme` - Dark mode boolean
- `cart` - Cart items array
- `user` - User object
- `wishlist` - Wishlist items array

## 🎬 Animation Libraries

- **Framer Motion**: Page transitions, entrance animations, micro-interactions
- **Tailwind CSS**: Utility-first styling

## 📱 Responsive Breakpoints

- Mobile: 320px - 768px
- Tablet: 768px - 1024px
- Desktop: 1024px+

## ♿ Accessibility

- Semantic HTML
- Keyboard navigation support
- Focus states on interactive elements
- ARIA labels where appropriate
- Color contrast compliance

## 🚀 Deployment

### Vercel
```bash
npm install -g vercel
vercel
```

### Netlify
```bash
npm run build
# Upload the dist/ folder to Netlify
```

### GitHub Pages
```bash
npm run build
# Deploy dist/ folder
```

## 📈 Performance

- Code splitting with React Router
- Lazy loading with Framer Motion
- Optimized images with img tags
- Efficient state management with Context API
- No unnecessary re-renders

## 🐛 Debugging

### React DevTools
- Inspect Context values
- Track component re-renders
- Debug state changes

### Browser Console
- Check API calls
- Verify localStorage
- Monitor animations

### Network Tab
- Monitor FakeStoreAPI requests
- Check response payloads
- Verify caching

## 📚 Learning Resources

- [React Documentation](https://react.dev)
- [React Router](https://reactrouter.com)
- [Framer Motion](https://www.framer.com/motion/)
- [Tailwind CSS](https://tailwindcss.com)
- [Context API](https://react.dev/reference/react/useContext)

## 🤝 Contributing

Feel free to fork, modify, and improve this project!

## 📄 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🙌 Credits

- Inspired by premium design agencies: Outcrowd, Cuberto, Ramotion
- Built with React, Tailwind CSS, Framer Motion
- Product data from FakeStoreAPI

## 📞 Support

For questions or issues:
1. Check the SETUP_GUIDE.md
2. Review component comments
3. Inspect React DevTools
4. Check browser console

---

**Made with ❤️ for modern web development**

Happy coding! 🚀
