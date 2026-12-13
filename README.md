# Pizza ordering app

A MERN-style pizza ordering project: a React front end and an Express API backed by MongoDB.

## Tech stack

- React with React Router
- Node.js and Express
- MongoDB with Mongoose

## What it does

- Sign up and log in
- Order a pizza, order a favourite or order a surprise
- Account page
- REST API for accounts (`/api/account`) and pizzas (`/api/pizza`)

## Project layout

- `backend/` API, models, controllers and routes
- `frontend/` React pages and components

## Getting started

The `package.json` files are missing from this repository, so install the packages by hand.

```bash
cd backend
npm init -y
npm install express mongoose dotenv cors bcrypt
# create .env containing MONGO_URI and PORT
node server.js
```

## Notes

- The front end needs a React project (React, React DOM, React Router) around `frontend/src`.
- `backend/Scripts/Admin.js` creates a test admin account with a default password. Change it before any real use.
