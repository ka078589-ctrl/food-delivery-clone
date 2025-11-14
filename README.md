# FoodHub - Food Delivery Website Clone

A complete food delivery platform built with Python and Flask, featuring restaurants, menu management, shopping carts, and order processing.

## Features

### Customer Features
- 🔍 Browse and search restaurants
- 📋 View detailed menu items with filters (vegetarian, vegan, spice level)
- 🛒 Add items to cart and manage quantities
- 💳 Checkout and place orders
- 📦 Track order status
- ⭐ Leave reviews and ratings

### Restaurant Features
- 🏪 Manage restaurant details and menu
- 📊 View incoming orders
- ✅ Update order status (pending → confirmed → preparing → on way → delivered)
- 📈 Monitor business analytics

### Admin Features
- 👥 Manage users and restaurants
- 📋 View all orders across the platform
- 🔧 System administration

## Project Structure

```
ibm project/
├── app/
│   ├── __init__.py           # Flask app initialization
│   ├── models/               # Database models
│   │   ├── user.py
│   │   ├── restaurant.py
│   │   ├── menu_item.py
│   │   ├── order.py
│   │   ├── order_item.py
│   │   ├── cart.py
│   │   ├── cart_item.py
│   │   └── review.py
│   ├── routes/               # API endpoints
│   │   ├── main.py
│   │   ├── restaurants.py
│   │   ├── orders.py
│   │   ├── cart.py
│   │   └── admin.py
│   ├── templates/            # HTML templates
│   │   ├── index.html
│   │   ├── restaurant.html
│   │   ├── cart.html
│   │   ├── login.html
│   │   └── ...
│   └── static/               # Static files
│       ├── css/
│       │   └── style.css
│       └── js/
│           └── main.js
├── run.py                    # Application entry point
├── requirements.txt          # Python dependencies
└── README.md                 # This file
```

## Installation

### Prerequisites
- Python 3.8+
- pip (Python package manager)

### Setup

1. **Clone/Navigate to the project directory:**
   ```bash
   cd "c:/Users/ka078/OneDrive/Desktop/ibm project"
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python -m venv venv
   source venv/Scripts/activate  # On Windows
   # or
   source venv/bin/activate      # On macOS/Linux
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application:**
   ```bash
   python run.py
   ```

5. **Access the application:**
   Open your browser and navigate to:
   ```
   http://localhost:5000
   ```

## Database

The application uses SQLite by default. The database file (`food_delivery.db`) will be created automatically when you first run the application.

### Database Models

- **User**: Customer, restaurant owner, and admin accounts
- **Restaurant**: Restaurant details and metadata
- **MenuItem**: Food items on restaurant menus
- **Cart**: User shopping carts
- **CartItem**: Individual items in cart
- **Order**: Customer orders
- **OrderItem**: Items in an order
- **Review**: Restaurant reviews and ratings

## API Endpoints

### Authentication
- `POST /auth/register` - Create new account
- `POST /auth/login` - User login
- `POST /auth/logout` - User logout

### Restaurants
- `GET /api/restaurants` - Get all restaurants
- `GET /restaurants/<id>` - View restaurant details
- `GET /restaurants/<id>/menu` - Get restaurant menu
- `GET /restaurants/<id>/reviews` - Get reviews

### Shopping Cart
- `GET /cart/view` - View cart page
- `GET /cart/api/get` - Get cart contents
- `POST /cart/api/add` - Add item to cart
- `PUT /cart/api/update/<id>` - Update item quantity
- `DELETE /cart/api/remove/<id>` - Remove item
- `DELETE /cart/api/clear` - Clear cart

### Orders
- `GET /orders/` - View user orders
- `GET /orders/<id>` - View order details
- `POST /orders/api/create` - Create new order
- `POST /orders/api/<id>/cancel` - Cancel order

### Admin
- `GET /admin/dashboard` - Admin dashboard
- `GET /admin/orders` - View all orders
- `PUT /admin/orders/<id>/status` - Update order status

## Configuration

Edit `app/__init__.py` to modify:
- Database URI
- Secret key for sessions
- Debug mode

## Frontend

The application includes a modern, responsive UI with:
- CSS Grid and Flexbox layouts
- Smooth animations and transitions
- Mobile-friendly design
- Dark/light mode support (customizable)

## Technologies Used

- **Backend**: Flask 3.0.0
- **Database**: SQLAlchemy with SQLite
- **Frontend**: HTML5, CSS3, JavaScript
- **Security**: Werkzeug for password hashing

## Future Enhancements

- [ ] Real-time order tracking with WebSockets
- [ ] Payment gateway integration (Stripe, PayPal)
- [ ] User authentication and JWT tokens
- [ ] Email/SMS notifications
- [ ] Advanced search and filtering
- [ ] Rating and recommendation system
- [ ] Multi-language support
- [ ] Mobile app (React Native/Flutter)
- [ ] Delivery partner tracking
- [ ] Analytics dashboard

## Development Tips

1. **Enable debug mode** for hot reload:
   ```python
   app.run(debug=True)
   ```

2. **Database reset**:
   Delete `food_delivery.db` and restart the app to create fresh database

3. **Sample data**:
   Create seed data by calling model creation methods

4. **Testing**:
   Use browser console for frontend testing
   Use Postman for API testing

## Troubleshooting

### Port already in use
Change the port in `run.py`:
```python
app.run(debug=True, host='0.0.0.0', port=5001)
```

### Database errors
Clear the database and restart:
```bash
rm food_delivery.db
python run.py
```

### Module not found
Ensure all dependencies are installed:
```bash
pip install -r requirements.txt
```

## License

This project is provided as-is for educational purposes.

## Support

For issues or questions, review the code comments or check the Flask/SQLAlchemy documentation.

---

**Happy coding! 🚀**
