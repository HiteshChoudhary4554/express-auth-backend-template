# Backend-Format
# Task-Tracker-Project-Backend

A modular Express backend structure with authentication.

## Tech stack

Node.js, Express 5, MongoDB, Mongoose, JWT, bcrypt, Joi, Multer, Cloudinary, Nodemailer

## Folder structure

- `server.js` - connects the database and starts the server
- `src/app.js` - Express app and routes
- `src/common` - config, middleware and utilities
- `src/modules/auth` - routes, controller, service, model and DTOs

Request flow: `Route → Validation → Controller → Service → Model`

## API (base path `/api/user`)

| Method | Endpoint | Job |
| --- | --- | --- |
| POST | `/register` | Sign up with avatar |
| POST | `/verify-email` | Verify email (Bearer token) |
| POST | `/login` | Login |
| PATCH | `/refresh` | New tokens (Bearer refresh token) |
| DELETE | `/logout` | Logout |
| POST | `/forgot-Password` | Get a reset token |
| POST | `/new-password` | Set a new password |
| GET | `/get-me` | Current user |
| GET | `/health` | Health check |

## Run locally

You need Node.js 20.19+, MongoDB, Cloudinary and a Mailtrap account.

```bash
git clone https://github.com/HiteshChoudhary4554/Backend-Format-Js.git
cd Backend-Format-Js
npm install
cp env.sample .env
```

Fill in the values in `.env`, then run:

```bash
npm start
```

Check: `http://localhost:5000/api/user/health`
