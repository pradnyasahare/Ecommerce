# E-Commerce Website

A full-stack e-commerce website built with Django, featuring product catalog, shopping cart, user authentication, and order management.

## Features

- 🛍️ Product catalog with categories
- 🛒 Shopping cart functionality
- 👤 User authentication (register, login, logout)
- 📦 Order management
- 🎨 Modern, responsive UI with Bootstrap
- 🔐 Admin panel for managing products and orders

## Setup Instructions

### Quick Setup (Windows)

1. Run the setup script:
   ```bash
   setup.bat
   ```

2. Create a superuser:
   ```bash
   python manage.py createsuperuser
   ```

3. Run the server:
   ```bash
   python manage.py runserver
   ```

### Manual Setup

#### 1. Create Virtual Environment

```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On Mac/Linux
python3 -m venv venv
source venv/bin/activate
```

#### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

#### 3. Run Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

#### 4. Create Superuser (Admin)

```bash
python manage.py createsuperuser
```
Follow the prompts to create an admin account.

#### 5. Run Development Server

```bash
python manage.py runserver
```

#### 6. Access the Application

- Website: http://127.0.0.1:8000/
- Admin Panel: http://127.0.0.1:8000/admin/

#### 7. Add Sample Data (Optional)

1. Login to the admin panel at http://127.0.0.1:8000/admin/
2. Add Categories (e.g., Electronics, Clothing, Books)
3. Add Products with images, descriptions, and prices
4. Start shopping!

## Project Structure

```
ecommerce/
├── manage.py
├── requirements.txt
├── ecommerce_project/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── store/          # Product catalog app
├── accounts/       # User authentication app
├── cart/          # Shopping cart app
└── orders/        # Order management app
```

## Usage

1. Register a new account or login
2. Browse products by category
3. Add products to cart
4. View cart and update quantities
5. Checkout to place an order
6. View order history in your profile

## Technologies Used

- Django 4.2.7
- Bootstrap 5 (for styling)
- SQLite (default database)
- Pillow (for image handling)

