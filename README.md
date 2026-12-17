# AnimeWorld Backend

REST API backend for **AnimeWorld**, an anime merchandise online store. It manages the product catalog, customers, orders, payments and favorites, and serves the data to the AnimeWorld frontend.

## Tech Stack

| Area | Tool |
|------|------|
| Language | Python 3 |
| Web framework | [Django 5.0](https://www.djangoproject.com/) |
| REST API | [Django REST Framework](https://www.django-rest-framework.org/) |
| Authentication | [Simple JWT](https://django-rest-framework-simplejwt.readthedocs.io/) (JSON Web Tokens) |
| Database | PostgreSQL (via `psycopg2`) |
| Media storage | [Cloudinary](https://cloudinary.com/) for product images |
| API documentation | [drf-yasg](https://drf-yasg.readthedocs.io/) (Swagger UI and ReDoc, OpenAPI 2.0) |
| CORS | `django-cors-headers` |
| Configuration | `python-decouple` (environment variables) |
| Static files | WhiteNoise |
| Application server | Gunicorn |

## Project Structure

```
animeworld_backend/   Django project: settings, root URLs, WSGI/ASGI entry points
api/                  Main app: models, serializers, views and API routes
manage.py             Django management script
requirements.txt      Python dependencies
```

## Data Model

- **Category**: product category.
- **Product**: name, description, price, Cloudinary image, category and average rating.
- **Client**: customer profile linked one-to-one with a Django `User` (phone, address).
- **Order** and **OrderDetail**: an order with its line items, totals, discount and status.
- **PaymentMethod** and **OrderPayment**: available payment methods and payments recorded against orders.
- **Favorite**: products a client marked as favorite.

## API Overview

| Endpoint | Description |
|----------|-------------|
| `POST /api/login/` | Obtain a JWT access/refresh token pair |
| `POST /api/token/verify/` | Verify a JWT |
| `GET /api/categories` | List categories |
| `GET /api/products/` | List products |
| `GET /api/categories/<category_name>/products/` | List products of a category |
| `GET /api/authenticated_products/` | Product list for authenticated users |
| `/api/user`, `/api/user/<id>` | Create, list, retrieve and update users |
| `/api/client`, `/api/client/<id>`, `/api/client/full`, `/api/client/byuser/<user_id>` | Manage client profiles |
| `/api/order` | Create and list orders |
| `/api/paymentmethod` | Create and list payment methods |
| `/api/order/payment` | Register and list order payments |
| `/api/favorites/`, `/api/favorites/<id>/` | Manage favorites |
| `POST /api/products/<id>/toggle_favorite/` | Add or remove a product from favorites |

Interactive documentation is available once the server is running:

- Swagger UI: `/`
- ReDoc: `/redoc/`
- Django admin: `/admin/`

## Getting Started

### Prerequisites

- Python 3.10+
- PostgreSQL
- A Cloudinary account

### Installation

```bash
git clone git@github.com:marco-soria/animeworld3b.git
cd animeworld3b
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Environment Variables

Create a `.env` file in the project root with the following keys:

```env
POSTGRES_DB=
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_HOST=
POSTGRES_PORT=

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

### Run

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API is then available at `http://127.0.0.1:8000/`.

## Deployment

For production, collect static files and serve the app with Gunicorn:

```bash
python manage.py collectstatic --noinput
gunicorn animeworld_backend.wsgi
```

WhiteNoise serves the compressed static files directly from the application.
