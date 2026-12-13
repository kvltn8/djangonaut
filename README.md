# Djangonaut – Abaya Shop

Djangonaut is an online abaya shopping application that allows customers to browse abayas, explore different product categories, view product details, and shop online.

The application provides a simple shopping experience where customers can discover products, add items to their shopping cart, leave reviews, and place orders. It also includes a backend for managing products, categories, images, and customer orders.

## Technologies Used

- Python
- Django
- Django REST Framework
- React
- Vite
- Supabase

## Features

- Browse and explore abaya products.
- View product details and images.
- Browse product categories.
- Add products to a shopping cart.
- Submit product reviews.
- Manage customer orders.

## Live Demo

- **Frontend:** https://djangonaut.vercel.app
- **Backend:** https://djangonautserver.onrender.com

## Getting Started

### Clone the repository

```bash
git clone https://github.com/kvltn8/djangonaut.git
cd djangonaut
```

### Backend Setup

```bash
cd backend
pip install pipenv
pipenv install
python manage.py migrate
python manage.py runserver
```

### Frontend Setup

Open another terminal:

```bash
cd abayashop-frontend
npm install
npm run dev
```

## Environment Variables

Create a `.env` file in the backend directory:

```env
SECRET_KEY=
DEBUG=True
DATABASE_URL=
SUPABASE_URL=
SUPABASE_SERVICE_KEY=
```

## Author

**Kaltun Abdullahi**

[GitHub Profile](https://github.com/kvltn8)