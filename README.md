# Pushan Food

A food delivery platform with a Flutter app for customers, merchants, shippers and admins, backed by a Django REST API.

See the brand and interface design in the [Pushan Food portfolio](https://ancoldly.github.io/smart_food_portfolio/).

<p align="center">
  <img src="docs/screenshot-home-user.png" width="240" alt="Customer home screen" />
  <img src="docs/screenshot-merchan-dashboard.png" width="240" alt="Merchant dashboard" />
  <img src="docs/screenshot-home-shipper.png" width="240" alt="Shipper home screen" />
</p>

## Features

| Role | What they can do |
| --- | --- |
| Customer | Find nearby stores, customise dishes, use vouchers, order, track deliveries, reorder and leave reviews |
| Merchant | Register a store, manage the menu, options, staff, opening hours, vouchers and campaigns, process orders and see revenue |
| Shipper | Register, go online, accept deliveries, follow a map route, and see earnings and a leaderboard |
| Admin | Approve stores and shippers, manage vouchers, and view users and statistics |

The platform also includes:

- **Product recommendations** based on user activity, item similarity and popularity
- **Distance-based delivery fees** calculated by the backend
- **Wallets** for customers, merchants and shippers

Orders move through `pending`, `preparing`, `delivering` and `completed`, or end as `cancelled`. Payments and wallets are for demonstration only and are not connected to a payment gateway.

## Tech stack

| Area | Technology |
| --- | --- |
| Mobile app | Flutter (Dart 3.2+), Provider, flutter_map |
| API | Python 3.10+, Django 5.2, Django REST Framework, SimpleJWT |
| Database | PostgreSQL |
| Maps | HERE tiles, routing, autosuggest and reverse geocoding |

## Getting started

You need Python 3.10+, PostgreSQL, the Flutter SDK and a [HERE](https://platform.here.com) API key.

```bash
git clone https://github.com/ancoldly/smart_food.git
cd smart_food
```

### Backend

The committed `venv` folder is specific to Windows, so create your own environment outside it:

```bash
cd smart_food_backend/smart_food_django
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install "Django==5.2.7" "djangorestframework==3.16.1" \
  "djangorestframework_simplejwt==5.5.1" "django-cors-headers==4.9.0" \
  "psycopg2-binary==2.9.11" "pillow==12.0.0"
```

Create a PostgreSQL database named `smart_food` and set its credentials in `smart_food_django/settings.py`. Then run:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API runs at `http://localhost:8000/api/` and Django admin at `http://localhost:8000/admin/`.

To use the admin screens in the app, also set that user's `role` to `admin`. New users are customers by default.

Build recommendations after the app has recorded some activity, and rerun the command to refresh them:

```bash
python manage.py train_recommendations
```

### Mobile app

Set your HERE key in these files under `smart_food_frontend/lib/presentation/screens/`:

- `client/order_tracking_screen.dart`
- `client/select_location_screen.dart`
- `shipper/shipper_home_screen.dart`

Then, from the repository root:

```bash
cd smart_food_frontend
flutter pub get
flutter run
```

The app calls `http://10.0.2.2:8000`, which reaches your computer from an Android emulator. For a physical device or iOS, replace that address throughout `lib/`.

## API overview

| Path | Purpose |
| --- | --- |
| `/api/users/` | Registration, login, tokens and profiles |
| `/api/address/` | Delivery addresses |
| `/api/stores/` | Stores, hours, vouchers, campaigns, tags and favourites |
| `/api/categories/`, `/api/products/` | Menus and product options |
| `/api/cart/`, `/api/orders/` | Carts, orders, deliveries, earnings and reviews |
| `/api/shippers/`, `/api/employees/` | Shippers and store staff |
| `/api/payments/`, `/api/vouchers/` | Payment methods, wallets and platform vouchers |
| `/api/notifications/` | Notifications |
| `/api/recommendations/` | Activity events, personal feed and similar products |

Most endpoints need an `Authorization: Bearer <access token>` header.

## Project structure

```text
smart_food_backend/smart_food_django/   # Django project, one app per domain
smart_food_frontend/lib/
├── core/           # Utilities
├── data/           # Models and API services
├── presentation/   # Routes, screens by role and widgets
└── providers/      # App state
docs/               # Screenshots
```

## Before you deploy

The settings are for local development. Move secrets to environment variables, set `DEBUG = False`, and restrict `ALLOWED_HOSTS` and CORS origins.

## More screenshots

<details>
<summary>Show all screens</summary>

<p align="center">
  <img src="docs/screenshot-cart.png" alt="cart screen" width="240" />
  <img src="docs/screenshot-category-merchant.png" alt="category-merchant screen" width="240" />
  <img src="docs/screenshot-category.png" alt="category screen" width="240" />
</p>

<p align="center">
  <img src="docs/screenshot-checkout.png" alt="checkout screen" width="240" />
  <img src="docs/screenshot-detail-merchan.png" alt="detail-merchan screen" width="240" />
  <img src="docs/screenshot-home-shipper.png" alt="home-shipper screen" width="240" />
</p>

<p align="center">
  <img src="docs/screenshot-home-user.png" alt="home-user screen" width="240" />
  <img src="docs/screenshot-hotline.png" alt="hotline screen" width="240" />
  <img src="docs/screenshot-info-store-detail.png" alt="info-store-detail screen" width="240" />
</p>

<p align="center">
  <img src="docs/screenshot-like.png" alt="like screen" width="240" />
  <img src="docs/screenshot-login.png" alt="login screen" width="240" />
  <img src="docs/screenshot-menu-shipper.png" alt="menu-shipper screen" width="240" />
</p>

<p align="center">
  <img src="docs/screenshot-merchan-dashboard.png" alt="merchan-dashboard screen" width="240" />
  <img src="docs/screenshot-money-shipper.png" alt="money-shipper screen" width="240" />
  <img src="docs/screenshot-money.png" alt="money screen" width="240" />
</p>

<p align="center">
  <img src="docs/screenshot-order-1.png" alt="order-1 screen" width="240" />
  <img src="docs/screenshot-product-detail.png" alt="product-detail screen" width="240" />
  <img src="docs/screenshot-product-merchant.png" alt="product-merchant screen" width="240" />
</p>

<p align="center">
  <img src="docs/screenshot-profile-merchant.png" alt="profile-merchant screen" width="240" />
  <img src="docs/screenshot-profile-shipper.png" alt="profile-shipper screen" width="240" />
  <img src="docs/screenshot-profile.png" alt="profile screen" width="240" />
</p>

<p align="center">
  <img src="docs/screenshot-search.png" alt="search screen" width="240" />
  <img src="docs/screenshot-store-detail.png" alt="store-detail screen" width="240" />
</p>

</details>
