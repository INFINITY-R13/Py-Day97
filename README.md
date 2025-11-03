# eCommerce Website with Payment Processing

A full-featured eCommerce platform built with Flask and Stripe payment integration.

## Features

- 🛍️ Product catalog with images and descriptions
- 🛒 Shopping cart functionality
- 👤 User authentication (register/login)
- 💳 Stripe payment processing
- 📦 Order management and history
- 📱 Responsive design
- 🔒 Secure password hashing

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure Stripe (Optional for Testing)

For testing, the app works with placeholder keys. For real payments:

1. Sign up at https://stripe.com
2. Get your test API keys from the Dashboard
3. Set environment variables (PowerShell):

```powershell
$env:STRIPE_SECRET_KEY="sk_test_your_secret_key_here"
$env:STRIPE_PUBLIC_KEY="pk_test_your_public_key_here"
```

Or (CMD):
```cmd
set STRIPE_SECRET_KEY=sk_test_your_secret_key_here
set STRIPE_PUBLIC_KEY=pk_test_your_public_key_here
```

### 3. Run the Application

```bash
python app.py
```

### 4. Initialize Database

**IMPORTANT:** On first run, visit this URL to create the database:
```
http://127.0.0.1:5000/init-db
```

You should see "Database initialized!" message.

### 5. Start Shopping

Now visit the main store:
```
http://127.0.0.1:5000
```

## How to Use

1. **Browse Products** - View available products on the home page
2. **Register** - Create a new account (username, email, password)
3. **Add to Cart** - Select quantity and add products to your cart
4. **View Cart** - Review items and proceed to checkout
5. **Checkout** - Enter payment details using Stripe

### Test Payment Cards

Use these test cards for payment testing:

- **Success**: `4242 4242 4242 4242`
- **Decline**: `4000 0000 0000 0002`
- **Requires Auth**: `4000 0025 0000 3155`

For all cards:
- Expiry: Any future date (e.g., 12/25)
- CVC: Any 3 digits (e.g., 123)
- ZIP: Any 5 digits (e.g., 12345)

## Project Structure

```
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── templates/
│   ├── base.html         # Base template
│   ├── index.html        # Product listing
│   ├── login.html        # Login page
│   ├── register.html     # Registration page
│   ├── cart.html         # Shopping cart
│   ├── checkout.html     # Checkout with Stripe
│   └── orders.html       # Order history
└── ecommerce.db          # SQLite database (created on init)
```

## Database Models

- **User**: Customer accounts
- **Product**: Product catalog
- **Order**: Purchase orders
- **OrderItem**: Individual items in orders

## Security Notes

- Passwords are hashed using Werkzeug's security functions
- Session management for user authentication
- Stripe handles sensitive payment data (PCI compliant)
- Use environment variables for API keys

## Testing

Use Stripe's test card numbers:
- Success: `4242 4242 4242 4242`
- Decline: `4000 0000 0000 0002`
- Requires authentication: `4000 0025 0000 3155`

## License

MIT License - feel free to use for learning and projects!
