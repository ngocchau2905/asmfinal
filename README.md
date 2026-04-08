# 🎩 TimeLux - Premium Luxury Watch Sales Platform

A modern, responsive e-commerce website built with HTML5, CSS3, JavaScript, and Bootstrap 5. Designed to showcase and sell premium luxury watches with a professional, elegant interface.

## 📋 Project Overview

**TimeLux** is a comprehensive luxury watch sales management system featuring modern design, responsive layout, and full e-commerce functionality including user authentication, shopping cart, and order management.

### Product Category
**Luxury Watch Sales Management System** - Premium timepieces for the discerning gentleman

## 🎯 Features

### ✨ Core Features
- **Responsive Design**: Fully responsive across all devices (mobile, tablet, desktop)
- **Modern UI**: Beautiful gradient designs with smooth animations
- **LocalStorage Integration**: Persistent data storage for cart, users, and orders
- **Form Validation**: Client-side JavaScript validation for all forms
- **Professional Navigation**: Sticky navbar with active link indicators

### 📄 Pages Included

1. **Home Page (index.html)** - 400+ lines
   - Hero section with call-to-action
   - Featured product showcase with 6 luxury watches
   - Feature highlights section
   - Smooth animations and interactive elements
   - Add to cart functionality

2. **Contact Page (contact.html)** - 350+ lines
   - Contact information display
   - Professional contact form with validation
   - Multiple inquiry categories
   - Form submission to localStorage
   - Business hours and location details

3. **Login Page (login.html)** - 300+ lines
   - Email and password authentication
   - Password visibility toggle
   - Remember me functionality
   - Form validation with error messages
   - Links to register page
   - Forgot password functionality

4. **Register Page (register.html)** - 350+ lines
   - User registration form
   - Password strength requirements display
   - Real-time password validation
   - Terms and conditions checkbox
   - Email duplicate checking
   - Comprehensive form validation

5. **Profile Page (profile.html)** - 350+ lines
   - User profile display with avatar
   - Tabbed interface (Personal Info, Order History, Settings)
   - Edit profile functionality
   - Password change capability
   - Order history management
   - Logout functionality

6. **My Cart Page (cart.html)** - 320+ lines
   - Shopping cart display
   - Quantity adjustment controls
   - Item removal functionality
   - Order summary with tax calculation
   - Checkout process
   - Empty cart state

## 🛠️ Technology Stack

### Frontend Technologies
- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with gradients, animations, and flexbox
- **JavaScript**: Form validation, cart management, localStorage integration
- **Bootstrap 5**: Responsive grid system and components
- **Font Awesome 6.4.0**: Professional icons

### Data Management
- **localStorage**: Client-side data persistence
- **JSON**: Data serialization

## 📊 Data Structure

### Users (localStorage)
```json
{
  "id": "timestamp",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "phone": "string",
  "gender": "string",
  "password": "string",
  "registrationDate": "date"
}
```

### Cart Items (localStorage)
```json
{
  "id": "timestamp",
  "name": "string",
  "price": "number",
  "quantity": "number"
}
```

### Orders (localStorage)
```json
{
  "id": "timestamp",
  "itemCount": "number",
  "total": "number",
  "date": "date",
  "status": "string",
  "items": "array"
}
```

## 🎨 Design Features

### Color Scheme
- **Primary**: #e94560 (Coral Red)
- **Secondary**: #f39c12 (Golden Orange)
- **Dark**: #1a1a2e (Navy Blue)
- **Light**: #f8f9fa (Soft White)

### UI Elements
- Gradient backgrounds
- Smooth animations and transitions
- Hover effects on interactive elements
- Modern card-based layouts
- Sticky navigation bar
- Responsive forms with real-time validation
- Professional typography

## 🚀 Getting Started

### Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd food
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - No server or build tools required

3. **Test the application**
   - Navigate through all pages
   - Register a new account
   - Login to your account
   - Add items to cart
   - View order history

### File Structure
```
/food
├── index.html          # Home page
├── contact.html        # Contact us page
├── login.html          # User login page
├── register.html       # User registration page
├── profile.html        # User profile page
├── cart.html           # Shopping cart page
└── README.md          # This file
```

## 🔒 Form Validation Rules

### Registration
- **First Name**: Required, non-empty
- **Last Name**: Required, non-empty
- **Email**: Valid format, not already registered
- **Phone**: Minimum 10 digits
- **Gender**: Must be selected
- **Password**: 
  - Minimum 8 characters
  - At least one uppercase letter
  - At least one lowercase letter
  - At least one number
  - Must match confirmation password
- **Terms**: Must be accepted

### Login
- **Email**: Valid format required
- **Password**: Minimum 6 characters

### Contact Form
- **Full Name**: Required, non-empty
- **Email**: Valid format required
- **Phone**: Valid format (optional but validated if provided)
- **Subject**: Must be selected
- **Message**: Minimum 10 characters

## 📱 Test Account

For testing purposes after deployment:
1. Click "Register" to create a new account
2. Fill in all required fields with valid information
3. Use password: `TestPass123` (meets all requirements)
4. After registration, login with your credentials
5. Browse products, add to cart, proceed to checkout

## 💾 LocalStorage Usage

The application uses browser localStorage to manage:
- **users**: Registered user accounts
- **cart**: Current shopping cart items
- **currentUser**: Currently logged-in user
- **contacts**: Contact form submissions
- **orders**: Order history

**Note**: All data is stored locally in the browser. Clearing cache will delete all data.

## 🌐 Deployment to GitHub Pages

### Prerequisites
- GitHub account
- Git installed on your computer
- Repository already initialized

### Steps

1. **Update repository URL**
   ```bash
   git remote set-url origin https://github.com/YOUR_USERNAME/repo-name.git
   ```

2. **Push to GitHub**
   ```bash
   git push -u origin master
   ```

3. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Navigate to Settings → Pages
   - Select Source: Deploy from a branch
   - Select Branch: master → Save
   - Your site will be available at: `https://YOUR_USERNAME.github.io/repo-name`

4. **Access your website**
   - Wait 1-2 minutes for GitHub Pages to build
   - Visit the URL provided in GitHub Pages settings
   - Share the link with others

## ✅ Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎓 Learning Outcomes

This project demonstrates:
- ✅ HTML5 semantic markup
- ✅ Responsive CSS3 design with Bootstrap
- ✅ Client-side form validation using JavaScript
- ✅ localStorage API for data persistence
- ✅ DOM manipulation and event handling
- ✅ Modern UI/UX best practices
- ✅ E-commerce workflows

## 🔐 Security Notes

**For Educational Purpose Only**:
- Passwords are stored in plain text (localStorage)
- No server-side validation
- For production, implement proper backend authentication
- Use HTTPS and secure API endpoints
- Implement server-side validation
- Use proper encryption for sensitive data

## 📝 Sample Product Data

The home page features 6 premium watch products:
1. **Elegance Pro** - $2,499.00
2. **Dynasty Classic** - $1,899.00
3. **Horizon Elite** - $3,299.00
4. **Midnight Sport** - $1,599.00
5. **Aurora Gold** - $4,999.00
6. **Silver Precision** - $899.00

## 🎯 Project Requirements Met

✅ **All HTML, CSS, JS in single HTML files** - No subfolders, all-in-one design
✅ **100+ lines per file** - Each page exceeds 300 lines
✅ **Navbar on every page** - Consistent navigation throughout
✅ **Bootstrap responsive design** - Mobile-first approach
✅ **JavaScript form validation** - All forms validated
✅ **localStorage integration** - Cart, users, orders management
✅ **Modern, beautiful design** - Professional gradients and animations
✅ **GitHub Pages deployment** - Ready to deploy

## 🤝 Contributing

This is a student project portfolio piece. For improvements or suggestions, please feel free to fork and enhance.

## 📄 License

This project is open source and available for educational purposes.

## 👤 About

**TimeLux** - Premium Luxury Watch Sales Platform
Created as a comprehensive e-commerce website demonstration project using HTML5, CSS3, JavaScript, and Bootstrap 5.

---

**Version**: 1.0.0  
**Last Updated**: April 2026  
**Status**: ✅ Production Ready

For support or questions, please contact: support@timelux.com
