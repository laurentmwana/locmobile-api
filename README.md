# Guest-to-Guest API

![Guest-to-Guest Logo](docs/logo.png)

**Guest-to-Guest** is a SaaS platform for intelligent event and invitation management.  
This is the **backend API** built with **Symfony 7** and **API Platform**, providing a robust system for managing events, guests, check-ins, and terminals.

---

## Technologies Used

-   **PHP 8.3 / Symfony 7**
-   **API Platform** for automatic REST/GraphQL endpoints
-   **Doctrine ORM** for database management
-   **PostgreSQL** as the main database
-   **JWT / OAuth2** for secure authentication
-   **VichUploaderBundle** for file and image uploads
-   **Symfony Messenger** for asynchronous tasks (emails, notifications)
-   **Docker** for development and deployment
-   **Redis** for caching and token management
-   **OpenAI API / TensorFlow** for AI features (prediction and fraud detection)

---

## 🚀 Main Features

-   Event management (create, update, delete)
-   Guest management and RSVP tracking
-   Unique QR code generation and validation
-   Multi-mode check-in: QR code, PIN, biometric (face/fingerprint)
-   Terminals/checkers management with permissions and logging
-   Notifications (email, SMS, push)
-   Offline mode for mobile terminals with automatic sync
-   Analytics and dashboard for organizers
-   AI assistant for recommendations, predictions, and fraud detection

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/laurentmwana/guest-to-guest-api.git
cd guest-to-guest-api
```

### 2. Install dependencies

```bash
composer install
```

### 3. Configure environment variables

Copy `.env` file:

```bash
cp .env.example .env
```

Edit the variables:

```dotenv
APP_ENV=dev
APP_SECRET=your_secret_key
DATABASE_URL="postgresql://user:password@127.0.0.1:5432/guest_to_guest?serverVersion=15&charset=utf8"
JWT_SECRET_KEY="%kernel.project_dir%/config/jwt/private.pem"
JWT_PUBLIC_KEY="%kernel.project_dir%/config/jwt/public.pem"
```

## Deployment

-   Use Docker Compose for a complete environment (PostgreSQL + Redis + Symfony)
-   Enable HTTPS in production
-   Configure cron jobs or Messenger workers for email/notification sending

## Documentation

-   [API Platform Documentation](https://api-platform.com/docs/)
-   [Symfony 7 Documentation](https://symfony.com/doc/current/index.html)
-   [LexikJWTAuthenticationBundle](https://github.com/lexik/LexikJWTAuthenticationBundle)

---

## Contact

Support: `support@guest-to-guest.com`
Official website: [https://guest-to-guest.com](https://guest-to-guest.com)
