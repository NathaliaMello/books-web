# books-web

Web frontend for [books-api](https://github.com/NathaliaMello/books-api/): browse, create and edit books and
categories, and rate books. Built with Next.js (App Router), React and TypeScript as a learning project.

<!-- Add 2 or 3 screenshots here, for example: -->
[Book list](docs/screenshots/books-list.png)
[New book](docs/screenshots/new_book_admin_only.png)
[Login](docs/screenshots/login.png)

## Features

- Registration and login (JWT issued by the API)
- Books: list, details, create and edit
- Categories: list, details and create
- Rate books 
- Friendly error and not-found pages

## Tech stack

- Next.js (App Router), React and TypeScript
- Tailwind CSS
- Component structure based on Atomic Design (atoms, molecules, organisms)
- Authentication state in a React context

## Project structure

```
src/
  app/            Routes (App Router): books, categories, login, register, error and not-found pages
  components/     atoms, molecules and organisms
  contexts/       AuthContext (logged-in user and token)
  services/       API client and services for auth, books and categories
  types/          Shared TypeScript types
```

All calls to the backend go through `services/api.ts`, and each feature has its own service
(`authService`, `bookService`, `categoryService`), so the pages don't know the details of the HTTP calls.

## Running locally

Prerequisites: Node.js v20 and the [books-api](https://github.com/NathaliaMello/books-api/)
running locally.

```bash
npm install
cp .env.example .env.local     # [CONFIRM: create this file, or describe the variable below]
npm run dev
```

| Variable | Description |
| --- | --- |
| NEXT_PUBLIC_API_URL | Base URL of books-api, for example http://localhost:8080 |

Open http://localhost:3000.

## Status

Complete as a learning project. The core features work: authentication, books, categories, ratings and the Google Books integration.

I stopped here on purpose. More endpoints would have been more of the same, so I moved on to a new challenge: microservices, in [ecommerce-quarkus](https://github.com/YOUR-USER/ecommerce-quarkus).
