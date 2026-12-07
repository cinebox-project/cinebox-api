<p align="center">
  <img src="https://i.imgur.com/XPuoV4A.png" width="30%" />
</p>

<h3 align="center">CineBox API</h3>

<p align="center">
    REST API that powers the CineBox mobile app, a Letterboxd-inspired platform for movies and TV shows. <br>
    Handles authentication, personal collections, ratings, reviews, favorites and TMDB data.
</p>

<br>

> This repository contains **only the API**. The web version of CineBox lives in the main repository: <br>
> [cinebox-film-catalog](https://github.com/leticialencar/cinebox-film-catalog).

<br>

## Features

- Token-based authentication (register, login and logout) with Laravel Sanctum
- Personal collection of movies and TV shows per user
- Rate titles and write/edit reviews
- Mark titles as favorites
- Global search across movies and TV shows (TMDB)
- Popular movies and TV shows feed
- Full title details: cast, director, writer, studios, genres, runtime and trailer
- Similar titles recommendations
- Avatar upload with Cloudinary (the previous avatar is removed when replaced)
- Every collection route is scoped to the authenticated user, so nobody can edit or delete another user's titles

<br>

## Tech Stack

- PHP 8.2+
- Laravel 12
- Laravel Sanctum (API token authentication)
- MySQL (local development) / PostgreSQL (production)
- TMDB API (movie and TV data provider)
- Cloudinary (avatar storage and CDN)

<br>

## How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/leticialencar/cinebox-api.git
cd cinebox-api
```

### 2. Install dependencies
```bash
composer install
```

### 3. Configure environment variables
```bash
cp .env.example .env
php artisan key:generate
```

Then update your `.env`:

```env
# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=cinebox
DB_USERNAME=root
DB_PASSWORD=

# TMDB
TMDB_API_KEY=your_tmdb_api_key

# Cloudinary (avatar upload)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_KEY=your_api_key
CLOUDINARY_SECRET=your_api_secret
```

You can get a TMDB API key in your [TMDB account settings](https://www.themoviedb.org/settings/api) and Cloudinary credentials in the [Cloudinary dashboard](https://cloudinary.com/console).

### 4. Run database migrations
```bash
php artisan migrate
```

### 5. Start the development server
```bash
php artisan serve
```

The API will be available at `http://localhost:8000/api`.

> If you are testing from a physical device or an emulator with the mobile app, use your machine's local IP instead of `localhost` (e.g. `php artisan serve --host=0.0.0.0`).

<br>

## Authentication

Protected routes use **Bearer tokens** issued by Laravel Sanctum. Log in or register to receive a token, then send it on every request:

```http
Authorization: Bearer <your_token>
Accept: application/json
```

Missing or invalid tokens return `401 Unauthorized`.

<br>

## Endpoints

Base path: `/api`

### Public

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/register` | Create an account and receive a token |
| `POST` | `/login` | Log in and receive a token |
| `GET` | `/media/popular` | Top 20 popular movies and TV shows, mixed and sorted by rating |

### Authenticated

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/logout` | Revoke the current token |
| `POST` | `/user/avatar` | Upload a new avatar (`multipart/form-data`, field `avatar`, image up to 4 MB) |
| `GET` | `/movies` | List the user's collection |
| `POST` | `/movies/store-from-api` | Add a TMDB title to the collection |
| `POST` | `/movies/save-or-update` | Create or update the user's rating and review for a title |
| `PATCH` | `/movies/{movie}/favorite` | Toggle favorite status |
| `DELETE` | `/movies/{movie}` | Remove a title from the collection |
| `GET` | `/media/search?q=` | Search movies and TV shows (minimum 2 characters, up to 6 results) |
| `GET` | `/media/{type}/{id}` | Full details of a title (`type` is `movie` or `tv`) |
| `GET` | `/movies/{type}/{id}/similar` | Up to 10 similar titles |

<br>

### Request examples

**Register**

`POST /api/register`

```json
{
  "name": "Maria",
  "email": "maria@example.com",
  "password": "12345678",
  "password_confirmation": "12345678"
}
```

Response `201`:

```json
{
  "user": { "id": 1, "name": "Maria", "email": "maria@example.com" },
  "token": "1|abc123..."
}
```

**Login**

`POST /api/login`

```json
{
  "email": "maria@example.com",
  "password": "12345678"
}
```

**Add a title to the collection**

`POST /api/movies/store-from-api`

```json
{
  "tmdb_id": 603,
  "title": "The Matrix",
  "release_year": 1999,
  "description": "A computer hacker learns the truth about reality.",
  "poster": "https://image.tmdb.org/t/p/w500/poster.jpg",
  "rating": 8.2,
  "media_type": "movie"
}
```

Returns `201` on success, or `409` if the title is already in the user's collection.

**Rate and review a title**

`POST /api/movies/save-or-update`

```json
{
  "tmdb_id": 603,
  "title": "The Matrix",
  "poster": "https://image.tmdb.org/t/p/w500/poster.jpg",
  "media_type": "movie",
  "user_rating": 9,
  "review": "A classic."
}
```

If the title is not in the collection yet, it is created with the rating and review. Otherwise only the rating and review are updated.

**Toggle favorite**

`PATCH /api/movies/12/favorite`

```json
{ "is_favorite": true }
```

**Title details**

`GET /api/media/movie/603`

```json
{
  "type": "movie",
  "title": "The Matrix",
  "description": "...",
  "poster": "https://image.tmdb.org/t/p/w500/...",
  "backdrop": "https://image.tmdb.org/t/p/original/...",
  "rating": "8.2",
  "release": "1999-03-31",
  "genres": "Action, Science Fiction",
  "director": "Lana Wachowski",
  "writer": "Lana Wachowski",
  "studios": "Warner Bros. Pictures, Village Roadshow Pictures",
  "trailer": "youtube_video_key",
  "hours": 2,
  "minutes": 16,
  "cast": [
    { "id": 6384, "name": "Keanu Reeves", "character": "Neo", "profile": "https://image.tmdb.org/t/p/w185/..." }
  ],
  "userData": null
}
```

`userData` contains the user's own record for that title (rating, review, favorite) when it is in their collection, and `null` otherwise.

<br>

## Data Model

**users**
- `name`, `email`, `password`
- `avatar` (Cloudinary URL) and `cloudinary_public_id`

**movies** (each row is a title in a user's collection)
- `user_id` (cascade on delete), `tmdb_id`, `media_type` (`movie` or `tv`)
- `title`, `genre`, `release_year`, `description`, `poster`
- `tmdb_rating`, `user_rating`, `review`, `is_favorite`

<br>

## Project Structure

```
app/
├── Http/Controllers/
│   ├── AuthController.php      # register, login, logout
│   ├── MovieController.php     # collection, TMDB search/details, favorites
│   └── ProfileController.php   # avatar upload
└── Models/
    ├── Movie.php
    └── User.php
routes/
└── api.php                     # API routes
```

<br>

## Future Improvements
- Google OAuth login
- Tags/genres system with custom user tags
- Collection status (`watched`, `want to watch`, `watching`)
- Pagination for the collection endpoint
- API documentation with OpenAPI/Swagger
- Social features (likes, sharing reviews between users)

<br>

## Author

Made with ❤️ by **Letícia Alencar** <br>
Personal project for learning and portfolio development.
And for those who love movies ;)

<br>

## Credits

Data provided by The Movie Database (TMDB).
https://www.themoviedb.org/

This project is not endorsed or certified by TMDB.

<br>

---

<div align="center">
⭐ If you liked this project, consider giving it a star — it helps a lot!

</div>
