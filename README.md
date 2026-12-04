RavenCafe ☕

A web-based café ordering system built with Python and Django.

RavenCafe allows customers to explore different menu categories, add products to their shopping cart, and place orders for scheduled pickup. It also provides an admin panel for managing products, categories, and customer orders.

---

📸 Screenshots

Homepage

"Homepage" (screenshots/homepage.png)

Menu

RavenCafe offers three main menu sections:

Desserts

"Desserts Menu" (screenshots/menu-1.png)

Cold Drinks

"Cold Drinks Menu" (screenshots/menu-2.png)

Hot Drinks

"Hot Drinks Menu" (screenshots/menu-3.png)

Shopping Cart

Customers can review their selected products, adjust quantities, and view the total price before checkout.

"Shopping Cart" (screenshots/cart.png)

Checkout

Customers can enter their contact information and choose a preferred pickup time.

"Checkout" (screenshots/checkout.png)

Disclaimer

"Disclaimer" (screenshots/disclaimer.png)

Order Confirmation

A confirmation page is displayed after a successful order placement.

"Order Confirmation" (screenshots/order-confirmation.png)

---

⚙️ Admin Panel

RavenCafe includes a Django admin panel for managing the café's data and orders.

Admin Dashboard

"Admin Dashboard" (screenshots/admin-dashboard.png)

Product Management

Add, edit, and manage products, including their names, descriptions, prices, images, categories, and availability.

"Product Management" (screenshots/admin-products.png)

Category Management

Create and manage menu categories.

"Category Management" (screenshots/admin-categories.png)

Order Management

View and manage customer orders through the admin panel.

"Order Management" (screenshots/admin-orders.png)

---

✨ Features

- Three Main Menu Sections: Desserts, Cold Drinks, and Hot Drinks.
- Product Categories: Organize products into different categories.
- Shopping Cart: Add products, update quantities, and calculate the total price.
- Session-Based Cart: Shopping cart functionality without requiring customer registration.
- Checkout: Collect customer name and phone number.
- Scheduled Pickup: Allow customers to select their preferred pickup time, with at least 30 minutes of preparation time.
- Disclaimer: Display important information before order placement.
- Order Confirmation: Show confirmation after a successful order.
- Admin Panel: Manage products, categories, and customer orders.
- Product Availability: Control which products are available for ordering.

---

🛠️ Technologies Used

- Python – Backend programming
- Django – Web framework
- HTML5 – Website structure
- CSS3 – Styling and layout
- JavaScript – Frontend interactions
- SQLite – Database

---

📂 Project Structure

RavenCafe/
│
├── RavenCafe/
│   ├── settings.py
│   ├── urls.py
│   ├── templates/
│   └── static/
│
├── Products/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
│
├── Orders/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
│
├── screenshots/
│
├── manage.py
├── requirements.txt
└── README.md

---

🚀 Installation and Setup

Follow these steps to run RavenCafe locally.

1. Clone the repository

git clone https://github.com/arinamzl/RavenCafe.git

2. Navigate to the project directory

cd RavenCafe

3. Install dependencies

pip install -r requirements.txt

4. Apply database migrations

python manage.py migrate

5. Create an admin account

python manage.py createsuperuser

6. Start the development server

python manage.py runserver

Open the website in your browser:

http://127.0.0.1:8000/

Access the admin panel:

http://127.0.0.1:8000/admin/

---

🔮 Future Improvements

- Online payment integration
- Order status tracking
- Enhanced order management
- Improved mobile responsiveness
- Deployment to a live server

---

👩‍💻 Author

Arina Mazloom

GitHub: "@arinamzl" (https://github.com/arinamzl)

---

RavenCafe☕