# E-Commerce Frontend — React & TypeScript

A modern e-commerce frontend built with React, TypeScript, and Vite.

The project provides a complete shopping experience, including authentication, product discovery, cart management, orders, reviews, and account settings. It communicates with a REST API and protects private pages using token-based authentication.

## Features

- User registration and login
- Token-based authentication
- Protected application routes
- Product listing and category browsing
- Product search
- Product details
- Shopping cart management
- Order creation and order history
- Product ratings and reviews
- Add product reviews
- User profile management
- Password updates
- Address creation, editing, viewing, and deletion
- Responsive component styling with SCSS modules
- User feedback and confirmation dialogs with SweetAlert2

## Tech Stack

- React 19
- TypeScript
- Vite
- React Router
- Axios
- Sass / SCSS Modules
- SweetAlert2
- ESLint
- Prettier

## Architecture

```text
User
  |
  v
React Application
  |
  |---- React Router
  |       - Public authentication pages
  |       - Protected shopping and account pages
  |
  |---- Axios Request Layer
  |       - REST API requests
  |       - Bearer token authentication
  |
  |---- REST API
          - Users and authentication
          - Products and reviews
          - Cart and orders
          - Addresses
```

## Main Flow

### Authentication

The application:

1. Sends the user's credentials to the API.
2. Stores the returned access token in `localStorage`.
3. Redirects authenticated users to the home page.
4. Prevents unauthenticated users from opening protected routes.

### Shopping

The application:

1. Loads products and categories from the API.
2. Allows users to search and browse available products.
3. Displays product information and customer reviews.
4. Adds selected products to the shopping cart.
5. Creates an order from the current cart.
6. Displays the user's order history.

## Application Routes

| Route | Description | Access |
| --- | --- | --- |
| `/User/Login` | User login | Public |
| `/User/SignUp` | Create a new account | Public |
| `/` | Products and categories | Protected |
| `/products/:id` | Product information and reviews | Protected |
| `/Cart` | Shopping cart | Protected |
| `/Orders` | Order history | Protected |
| `/User/Settings` | Profile, password, and addresses | Protected |

## API Integration

The frontend expects the backend API to run at:

```text
http://localhost:3000
```

Requests to protected endpoints include the stored token:

```http
Authorization: Bearer <token>
Content-Type: application/json
```

Main API resources used by the application:

```text
/auth
/users
/home
/products
/cart
/orders
/addresses
```

## Local Setup

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- A compatible backend API running on port `3000`

### Install Dependencies

```bash
npm install
```

### Run the Application

Start the development server:

```bash
npm run dev
```

Vite will print the local development URL in the terminal.

## Available Scripts

### Development

```bash
npm run dev
```

Runs the application with Vite's development server and hot module replacement.

### Production Build

```bash
npm run build
```

Runs the TypeScript compiler and creates an optimized production build in `dist`.

### Preview

```bash
npm run preview
```

Serves the production build locally for previewing.

### Lint

```bash
npm run lint
```

Checks the project with ESLint.

## Project Structure

```text
src/
|-- api/                 Shared API client
|-- components/
|   |-- Categories/      Product categories
|   |-- Home/            Store home page
|   |-- ItemCards/       Products, cart, orders, and reviews
|   |-- Navbar/          Navigation and search
|   |-- services/        HTTP request builder
|   `-- User/            Authentication and account settings
|-- Footer/              Application footer
|-- Interfaces/          Shared TypeScript interfaces
|-- App.tsx              Routes and application structure
|-- ProtectedRoute.tsx   Authentication route guard
`-- main.tsx             Application entry point
```

## Future Improvements

- Move the API base URL to an environment variable
- Add automated unit and integration tests
- Add loading skeletons and centralized error handling
- Improve accessibility and keyboard navigation
- Add product favorites and wish lists
- Add payment gateway integration
- Add pagination and advanced filtering
- Add Docker support
- Deploy the frontend to a cloud hosting provider
