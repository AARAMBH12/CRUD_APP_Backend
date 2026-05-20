# CRUD App Backend

A simple Node.js backend API for managing products with Create, Read, Update, and Delete operations.

## Features

- ✅ Create products
- ✅ Read all products
- ✅ Read single product by ID
- ✅ Update product details
- ✅ Delete products
- ✅ MongoDB integration
- ✅ Express.js REST API

## Tech Stack

- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **Nodemon** - Development server auto-reload

## Installation

1. Clone the repository:

```bash
git clone https://github.com/AARAMBH12/CRUD_APP_Backend.git
cd CRUD_APP_Backend
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the root directory:

```bash
MONGODB_URI=mongodb://localhost:27017/Node-API
```

4. Make sure MongoDB is running locally on port 27017

## Usage

Start the development server:

```bash
npm run dev
```

The server will run on `http://localhost:3000`

## API Endpoints

### Get all products

```
GET /api/products
```

### Get a single product

```
GET /api/products/:id
```

### Create a product

```
POST /api/products
Content-Type: application/json

{
  "name": "Product Name",
  "quantity": 10,
  "price": 100,
  "image": "image-url"
}
```

### Update a product

```
PUT /api/products/:id
Content-Type: application/json

{
  "name": "Updated Name",
  "quantity": 20,
  "price": 150
}
```

### Delete a product

```
DELETE /api/products/:id
```

## Project Structure

```
├── models/
│   └── product.model.js      # Product schema
├── routes/
│   └── product.route.js      # API routes
├── controllers/
│   └── product.controller.js # Business logic
├── index.js                  # Main server file
├── package.json              # Dependencies
├── .env                       # Environment variables
└── README.md                 # This file
```

## Scripts

- `npm run dev` - Start development server with auto-reload
- `npm run serve` - Start production server
- `npm test` - Run tests (if configured)

## Environment Variables

Create a `.env` file with:

```
MONGODB_URI=mongodb://localhost:27017/Node-API
```

## MongoDB Setup

Make sure MongoDB is installed and running:

**Windows:**

```bash
mongod
```

**macOS (with Homebrew):**

```bash
brew services start mongodb-community
```

**Docker:**

```bash
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

## Error Troubleshooting

**MongoDB Connection Error:**

- Ensure MongoDB is running locally
- Check if port 27017 is available
- Verify `.env` file has correct `MONGODB_URI`

**Port 3000 Already in Use:**

```bash
npx kill-port 3000
```

## License

ISC

## Author

AARAMBH12

---

**Note:** Make sure to update your GitHub repository URL and credentials before pushing.
