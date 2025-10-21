# E-Commerce Product Showcase

A modern, responsive e-commerce product showcase built with React, Tailwind CSS, and the Fake Store API.

🔗 **[Live Demo](#)** _(Add your deployed URL here)_

## Screenshots

_Add screenshots of your application here to showcase the features:_
- Homepage with product grid
- Filter and search functionality
- Product detail modal
- Shopping cart sidebar
- Mobile responsive view

## Features

- **Product Listing**: Browse products with images, prices, categories, and ratings
- **Filtering**: Filter products by category
- **Search**: Search products by name
- **Sorting**: Sort by price (low/high), name, or rating
- **Product Details**: View detailed product information in a modal
- **Shopping Cart**:
  - Add products to cart with success notification
  - Update quantities
  - Remove items
  - Persistent storage using localStorage
  - Floating cart preview with item count
- **Responsive Design**: Fully responsive layout that works on all devices

## Tech Stack

- **React** - UI framework
- **Tailwind CSS** - Styling
- **Vite** - Build tool
- **Fake Store API** - Product data (https://fakestoreapi.com)

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Navigate to the project directory:
```bash
cd ecommerce-showcase
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and visit `http://localhost:5173`

## Project Structure

```
ecommerce-showcase/
├── src/
│   ├── components/
│   │   ├── CartPreview.jsx      # Shopping cart sidebar
│   │   ├── FilterBar.jsx        # Search, filter, and sort controls
│   │   ├── ProductCard.jsx      # Individual product card
│   │   ├── ProductList.jsx      # Product grid with filtering logic
│   │   └── ProductModal.jsx     # Product details modal
│   ├── hooks/
│   │   ├── useProducts.js       # Fetch products and categories
│   │   └── useCart.js           # Cart state management
│   ├── App.jsx                  # Main application component
│   ├── index.css                # Tailwind imports
│   └── main.jsx                 # App entry point
├── package.json
├── tailwind.config.js
└── vite.config.js
```

## Features Breakdown

### Filtering & Search
- Filter by category (electronics, jewelry, men's clothing, women's clothing)
- Real-time search by product name
- Sort by price, name, or rating

### Shopping Cart
- Persistent cart using localStorage
- Add/remove items
- Update quantities with +/- buttons
- Live cart total calculation
- Floating cart button with item count badge
- Slide-out cart sidebar

### Responsive Design
- Mobile-first approach
- Grid layout adapts to screen size:
  - 1 column on mobile
  - 2 columns on small tablets
  - 3 columns on tablets
  - 4 columns on desktop

## API Reference

This project uses the [Fake Store API](https://fakestoreapi.com):
- `GET /products` - Fetch all products
- `GET /products/categories` - Fetch all categories

## Deployment

### Deploy to Vercel (Recommended)

1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Vercel will auto-detect Vite and deploy!

### Deploy to Netlify

1. Push your code to GitHub
2. Go to [netlify.com](https://netlify.com)
3. Click "Add new site" → "Import an existing project"
4. Connect to GitHub and select your repository
5. Build settings:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
6. Click "Deploy"

### Deploy to GitHub Pages

1. Install gh-pages:
```bash
npm install -D gh-pages
```

2. Add to `package.json`:
```json
"homepage": "https://yourusername.github.io/ecommerce-showcase",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}
```

3. Deploy:
```bash
npm run deploy
```

### Build Locally

To create a production build:
```bash
npm run build
```

The optimized files will be in the `dist` folder.

## Future Enhancements

- User authentication
- Product reviews
- Wishlist functionality
- Order history
- Payment integration
- Product comparison
- Advanced filtering (price range, rating)

## License

MIT
