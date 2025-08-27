# RustynKart Frontend

![Build Status](https://img.shields.io/badge/build-passing-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue) ![npm version](https://img.shields.io/badge/npm-v10.8.1-blue) ![Coverage](https://img.shields.io/badge/coverage-0%25-red)

A modern, responsive e-commerce frontend built with React and Vite, designed to provide a seamless shopping experience. It features comprehensive product browsing, secure user authentication (including Google OAuth), efficient cart management, order placement, and an innovative AI-powered voice navigation system. This repository contains the client-side application for the RustynKart platform.

## Table of Contents

- [Key Features](#key-features)

- [Architecture Overview](#architecture-overview)

- [Tech Stack](#tech-stack)

- [Getting Started](#getting-started)

  - [Prerequisites](#prerequisites)

  - [Installation](#installation)

- [Configuration](#configuration)

- [Usage](#usage)

- [Project Structure](#project-structure)

- [Scripts](#scripts)

- [Roadmap](#roadmap)

- [Contributing](#contributing)

- [Testing](#testing)

- [License](#license)

- [Acknowledgements](#acknowledgements)

## Key Features

-   **User Authentication**: Secure login, registration, and Google OAuth integration.

-   **Product Catalog**: Browse a wide range of products with filtering options by category and sub-category.

-   **Shopping Cart**: Add, update quantities, and remove items from your cart.

-   **Order Management**: Place orders and view your complete order history.

-   **Responsive Design**: Optimized for various screen sizes using Tailwind CSS.

-   **AI-Powered Voice Navigation**: Navigate through the application using voice commands (e.g., "open search", "go to cart").

-   **Backend API Integration**: Seamless communication with the RustynKart backend for data operations.

-   **Toast Notifications**: Provides real-time user feedback for actions and errors.

-   **Client-Side Routing**: Fast and dynamic page transitions with React Router DOM.

## Architecture Overview

The RustynKart Frontend is a Single Page Application (SPA) built with React.js and Vite. It follows a component-based architecture, leveraging React Context API for global state management (user data, shop data, authentication status). Styling is handled efficiently with Tailwind CSS for a utility-first approach.

Communication with the backend API is managed through Axios, with interceptors configured for automatic JWT token attachment and error handling. User authentication utilizes `localStorage` for token storage and integrates with Firebase for Google OAuth. The application also incorporates the Web Speech API for its unique voice navigation feature, enhancing accessibility and user experience. Routing is handled by React Router DOM, providing a smooth navigation flow between different sections of the e-commerce platform.

## Tech Stack


| Area | Tool | Version |
|---|---|---|
|---|---|---|
| Frontend Framework | React.js | 19.x |
| Build Tool | Vite | 6.x |
|---|---|---|
| Styling | Tailwind CSS | 4.x |
| Routing | React Router DOM | 7.x |
|---|---|---|
| API Client | Axios | 1.x |
| Authentication | Firebase | 11.x |
|---|---|---|
| Google OAuth | @react-oauth/google | 0.12.x |
| State Management | React Context API | - |
|---|---|---|
| UI Notifications | React Toastify | 11.x |
| Linter | ESLint | 9.x |
|---|---|---|

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

Before you begin, ensure you have the following installed:

-   [Node.js](https://nodejs.org/en/) (LTS version recommended)

-   [npm](https://www.npmjs.com/) (comes with Node.js) or [Yarn](https://yarnpkg.com/) or [pnpm](https://pnpm.io/)

### Installation

1.  **Clone the repository:**

```bash

    git clone https://github.com/nidhibansal3105/rustynKart.git
    cd rustynKart

```

2.  **Install dependencies:**

```bash

    npm install
    # or
    yarn install
    # or
    pnpm install

```

## Configuration

The application uses environment variables for sensitive information and external service keys. Create a `.env` file in the root of the project based on the `.env.example` (if provided, otherwise create one manually) and populate it with the following:


| ENV | Description | Example |
|---|---|---|
|---|---|---|
| `VITE_FIREBASE_APIKEY` | Firebase API key for Google authentication. | `AIzaSyC...` |
| `VITE_RAZORPAY_KEY_ID` | Razorpay API key for payment processing. | `rzp_test_...` |
|---|---|---|
| `VITE_BACKEND_API_URL` | Base URL for the RustynKart backend API. | `https://rustynkart-backend.onrender.com` |

* *Note**: The `VITE_BACKEND_API_URL` is currently hardcoded in `src/auth/AuthProvider.jsx` and proxied in `vite.config.js`. It is highly recommended to manage this via an environment variable for flexibility and security.

## Usage

To start the development server:

```bash

npm run dev

# or
yarn dev

# or
pnpm dev

```

This will start the application, typically on `http://localhost:5174` (as configured in `vite.config.js`). You can then:

-   **Register/Login**: Create a new account or log in using email/password or Google.

-   **Browse Products**: Explore the latest collections and best sellers.

-   **Add to Cart**: Select products and add them to your shopping cart.

-   **Place Orders**: Proceed to checkout and complete your purchase.

-   **Voice Navigation**: Use voice commands (e.g., "open search", "go to cart", "open about page") by clicking the AI icon to navigate hands-free.

## Project Structure

```

.
├── public/
│   ├── ai.png
│   ├── back1.jpg
│   ├── ... (other assets)
│   └── vite.svg
├── src/
│   ├── assets/
│   │   ├── ai.png
│   │   ├── about.jpg
│   │   └── ... (images, audio)
│   ├── auth/
│   │   └── AuthProvider.jsx
│   ├── component/
│   │   ├── Ai.jsx
│   │   ├── Backgound.jsx
│   │   ├── BestSeller.jsx
│   │   ├── Card.jsx
│   │   ├── CartTotal.jsx
│   │   ├── Footer.jsx
│   │   ├── Hero.jsx
│   │   ├── LatestCollection.jsx
│   │   ├── Loading.jsx
│   │   ├── Nav.jsx
│   │   ├── NewLetterBox.jsx
│   │   ├── OurPolicy.jsx
│   │   ├── RelatedProduct.jsx
│   │   ├── TestAuth.jsx
│   │   └── Title.jsx
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   ├── ShopContext.jsx
│   │   └── UserContext.jsx
│   ├── pages/
│   │   ├── About.jsx
│   │   ├── Cart.jsx
│   │   ├── Collections.jsx
│   │   ├── Contact.jsx
│   │   ├── Home.jsx
│   │   ├── Login.jsx
│   │   ├── NotFound.jsx
│   │   ├── Order.jsx
│   │   ├── PlaceOrder.jsx
│   │   ├── Product.jsx
│   │   ├── ProductDetail.jsx
│   │   └── Registration.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── utils/
│   └── Firebase.js
├── .env.example
├── eslint.config.js
├── package.json
├── README.md
└── vite.config.js

```

## Scripts

The following scripts are available in `package.json`:


| Command | Description |
|---|---|
|---|---|
| `dev` | Starts the local development server with hot module replacement. |
| `build` | Compiles the project for production deployment. |
|---|---|
| `lint` | Runs ESLint to check for code quality issues. |
| `preview` | Serves the production build locally for testing. |
|---|---|

## Roadmap

-   [ ] Implement more robust error handling and user feedback mechanisms.
