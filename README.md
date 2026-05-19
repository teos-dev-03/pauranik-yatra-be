# Pauranik Yatra — Backend

REST API backend for the Pauranik Yatra platform — a religious and heritage pilgrimage booking service.

> **Status:** Under active development.

this is for testing 

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express
- **Package Manager:** npm

## Getting Started

### Prerequisites

- Node.js >= 18.x
- npm >= 9.x

### Installation

```bash
npm install
```

### Running the Server

```bash
# Development
npm run dev

# Production
npm start
```

### Environment Variables

Create a `.env` file in the root directory:

```env
PORT=3000
NODE_ENV=development
DATABASE_URL=
JWT_SECRET=
```

## Project Structure

```
pauranik-yatra-be/
├── src/
│   ├── routes/        # Express route definitions
│   ├── controllers/   # Request handlers
│   ├── services/      # Business logic
│   ├── models/        # Data models
│   ├── middleware/    # Custom middleware
│   └── app.js         # Express app setup
├── .env.example
├── package.json
└── README.md
```

## API Documentation

API docs will be available at `/api/docs` once the server is running.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## License

ISC