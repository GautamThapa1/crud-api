# Posts API — Laravel 12 + Sanctum

A RESTful API for managing posts with token-based authentication, built with Laravel 11 and Laravel Sanctum. Only authenticated users can create posts, and only the owner of a post can modify or delete it.

---

## Features

- User registration and login with token-based authentication (Laravel Sanctum)
- Authenticated users can create, view, update, and delete posts
- Authorization via Laravel Policies — users cannot modify or delete posts they do not own
- Unauthenticated requests to protected routes are rejected with a `401 Unauthorized` response
- Unauthorized ownership violations return a `403 Forbidden` response
- Tested manually using Postman

---

## Tech Stack

- **Framework:** Laravel 12
- **Authentication:** Laravel Sanctum (token-based)
- **Authorization:** Laravel Policies
- **Language:** PHP

---

## API Endpoints

### Auth

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/register` | Register a new user | No |
| POST | `/api/login` | Login and receive an API token | No |
| POST | `/api/logout` | Logout and revoke current token | Yes |
| GET | `/api/user` | Get the authenticated user's info | Yes |

### Posts

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/posts` | List all posts | Yes |
| POST | `/api/posts` | Create a new post | Yes |
| GET | `/api/posts/{post}` | View a single post | Yes |
| PUT/PATCH | `/api/posts/{post}` | Update a post (owner only) | Yes |
| DELETE | `/api/posts/{post}` | Delete a post (owner only) | Yes |

---

## Authentication

This API uses **token-based authentication** via Laravel Sanctum.

1. Register or log in to receive a plain-text API token
2. Include the token in the `Authorization` header for all protected requests:

```
Authorization: Bearer YOUR_TOKEN_HERE
```

---

## Authorization

Post modification and deletion are protected by a **Laravel Policy**. If a logged-in user attempts to update or delete a post they do not own, the API returns:

```json
{
  "message": "This action is unauthorized."
}
```

with a `403 Forbidden` status.

---

## Getting Started

### Requirements

- PHP 8.2+
- Composer
- MySQL or any supported database

### Installation

```bash
# Clone the repository
git clone https://github.com/GautamThapa1/crud-api.git
cd crud-api

# Install dependencies
composer install

# Copy environment file and configure your database
cp .env.example .env
php artisan key:generate

# Run migrations
php artisan migrate

# Start the development server
php artisan serve
```

---

## Testing with Postman

All endpoints were tested manually using Postman. Recommended testing flow:

1. `POST /api/register` — create a user account
2. `POST /api/login` — retrieve your API token
3. Copy the token and set it as a Bearer token in Postman's **Authorization** tab
4. Use the Posts endpoints to create, read, update, and delete posts
5. Try updating or deleting another user's post to verify the `403` policy response

---

## License

This project is open-source and available under the [MIT License](LICENSE).