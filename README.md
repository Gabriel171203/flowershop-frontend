# 🌸 FlowerShop Indah - Frontend

Modern, responsive e-commerce frontend for flower shop with seamless payment integration.

## 🎨 Features

### User Interface
- **Product Gallery** - Beautiful flower arrangement displays
- **Shopping Cart** - Real-time cart management
- **Checkout Flow** - Multi-step secure checkout
- **Payment Integration** - Midtrans payment gateway
- **Order Confirmation** - Real-time payment status

### Design System
- **Responsive Design** - Mobile-first approach
- **Modern UI** - Clean, professional interface
- **Smooth Animations** - Micro-interactions and transitions
- **Accessibility** - WCAG 2.1 compliant
- **Performance** - Optimized loading and interactions

## 🛠️ Technology Stack

### Frontend Technologies
- **HTML5** - Semantic markup structure
- **CSS3** - Tailwind CSS + custom animations
- **JavaScript (ES6+)** - Modern JavaScript features
- **Fetch API** - Asynchronous data handling
- **Local Storage** - Cart persistence
- **Midtrans Snap.js** - Payment processing

### Key Features
- **No Framework Dependencies** - Vanilla JavaScript
- **Progressive Enhancement** - Works without JavaScript
- **Component-Based** - Modular, reusable code
- **API Integration** - RESTful backend communication

## 🚀 Deployment

### Live Site
- **URL**: [https://flowershop-frontend.vercel.app](https://flowershop-frontend.vercel.app)
- **Platform**: Vercel (Static Site Hosting)
- **CDN**: Global content delivery
- **SSL**: Automatic HTTPS

### Build Process
```bash
# No build step required - static files
# Just deploy HTML, CSS, and JavaScript
```

## 📁 Project Structure

```
flowershop-frontend/
├── index.html              # Homepage
├── products.html           # Product catalog
├── checkout.html           # Checkout process
├── about.html              # About page
├── contact.html            # Contact page
├── script.js               # Main JavaScript logic
├── assets/                 # Static assets
│   ├── images/            # Product images
│   └── icons/             # UI icons
└── vercel.json            # Vercel configuration
```

## 🔧 Configuration

### Environment Variables
```javascript
// API Configuration
const API_BASE_URL = 'https://flowershop-backend.onrender.com';
const MIDTRANS_CLIENT_KEY = 'SB-MID-client-xxxxxxxxx';
```

### Vercel Configuration
```json
{
  "version": 2,
  "builds": [
    {"src": "**/*.html", "use": "@vercel/static"},
    {"src": "**/*.js", "use": "@vercel/static"}
  ],
  "routes": [
    {"src": "/(.*)", "dest": "/$1"}
  ]
}
```

## 🎯 Core Functionality

### Product Management
```javascript
// Load products from API
async function loadProducts() {
  const response = await fetch(`${API_BASE_URL}/api/products`);
  const products = await response.json();
  renderProducts(products.data);
}
```

### Shopping Cart
```javascript
// Add to cart
function addToCart(productId, productName, price) {
  cart.push({
    id: productId,
    name: productName,
    price: price,
    quantity: 1
  });
  updateCartUI();
}
```

### Payment Processing
```javascript
// Midtrans payment
function processMidtransPayment(orderData) {
  snap.pay(transactionToken, {
    onSuccess: function(result) {
      saveOrderToDatabase(result);
    }
  });
}
```

## 📱 Responsive Design

### Breakpoints
- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

### Mobile Optimizations
- **Touch-friendly** buttons and interactions
- **Swipe gestures** for product gallery
- **Optimized forms** for mobile input
- **Fast loading** compressed images

## 🎨 UI Components

### Product Cards
```html
<div class="product-card" data-id="24">
  <div class="product-image">
    <img src="flower-image.jpg" alt="Product Name">
  </div>
  <div class="product-info">
    <h3>Bouquet Spesial</h3>
    <p class="price">Rp 135,000</p>
    <button class="add-to-cart">Add to Cart</button>
  </div>
</div>
```

### Shopping Cart
```html
<div id="cart-sidebar" class="cart-sidebar">
  <div class="cart-header">
    <h3>Shopping Cart</h3>
    <button class="close-cart">×</button>
  </div>
  <div id="cart-items"></div>
  <div class="cart-footer">
    <button class="checkout-btn">Checkout</button>
  </div>
</div>
```

## 🔒 Security Features

### Client-Side Security
- **Input Validation** - Form data validation
- **XSS Prevention** - Safe DOM manipulation
- **CSRF Protection** - Secure API calls
- **Data Sanitization** - Clean user inputs

### Payment Security
- **Midtrans Integration** - PCI DSS compliant
- **Tokenization** - Secure payment data
- **3D Secure** - Additional verification
- **Webhook Verification** - Secure notifications

## 📊 Performance Optimization

### Image Optimization
- **WebP Format** - Modern image compression
- **Lazy Loading** - Load images on demand
- **Responsive Images** - Device-appropriate sizes
- **CDN Delivery** - Fast image serving

### Code Optimization
- **Minification** - Compressed JavaScript/CSS
- **Tree Shaking** - Remove unused code
- **Code Splitting** - Load only needed code
- **Caching** - Browser cache optimization

## 🧪 Testing

### Manual Testing
- **Cross-browser** - Chrome, Firefox, Safari, Edge
- **Mobile Testing** - iOS Safari, Android Chrome
- **Responsive Testing** - Various screen sizes
- **Payment Testing** - Midtrans sandbox environment

### Test Scenarios
```javascript
// Test payment flow
describe('Payment Flow', () => {
  test('should add product to cart', () => {
    addToCart(24, 'Test Product', 135000);
    expect(cart.length).toBe(1);
  });
  
  test('should process payment successfully', () => {
    // Mock Midtrans success
    const result = mockMidtransSuccess();
    expect(result.status_code).toBe('200');
  });
});
```

## 🔄 API Integration

### Backend Communication
```javascript
// API Base URL
const API_BASE = 'https://flowershop-backend.onrender.com';

// Fetch products
const products = await fetch(`${API_BASE}/api/products`);

// Save order
const order = await fetch(`${API_BASE}/api/orders/save`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(orderData)
});
```

### Error Handling
```javascript
try {
  const response = await fetch(url);
  if (!response.ok) throw new Error('Network error');
  return await response.json();
} catch (error) {
  console.error('API Error:', error);
  showUserError('Something went wrong. Please try again.');
}
```

## 📈 Analytics & Monitoring

### User Tracking
- **Page Views** - Track user engagement
- **Conversion Events** - Checkout completion
- **Error Tracking** - JavaScript errors
- **Performance Metrics** - Load times

### Implementation
```javascript
// Track conversion
function trackConversion(orderData) {
  gtag('event', 'purchase', {
    transaction_id: orderData.order_number,
    value: orderData.total_amount,
    currency: 'IDR'
  });
}
```

## 🎯 Future Enhancements

### Planned Features
- **Progressive Web App** - Offline capabilities
- **Image Gallery** - Product zoom functionality
- **Search Feature** - Product search and filtering
- **Wishlist** - Save favorite products
- **Reviews** - Customer feedback system

### Technical Improvements
- **TypeScript Migration** - Type safety
- **Testing Framework** - Automated testing
- **Bundle Optimization** - Smaller bundle sizes
- **Service Worker** - Offline support

## 🛠️ Development

### Local Development
```bash
# Clone repository
git clone https://github.com/yourusername/flowershop-frontend.git

# Start local server
cd flowershop-frontend
python -m http.server 3003
# or use any static server
npx serve .
```

### Code Style
- **ESLint** - Code quality
- **Prettier** - Code formatting
- **Git Hooks** - Pre-commit checks
- **Documentation** - Inline comments

## 📞 Support

### Get Help
- **Documentation**: README files
- **Issues**: GitHub Issues
- **Discussions**: GitHub Discussions
- **Email**: [your.email@example.com]

### Contributing
1. Fork the repository
2. Create feature branch
3. Make changes
4. Add tests
5. Submit pull request

---

**Built with ❤️ for modern web experiences**

*Frontend of FlowerShop Indah E-Commerce Platform*
