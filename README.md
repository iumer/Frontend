# Product Manager: React Frontend

> 📦 **Archived learning project (2020).** Kept for reference and no longer maintained.

A small React single-page app to list, add, edit and delete products. It talks to the companion REST API in **[iumer/Backend](https://github.com/iumer/Backend)**.

![React](https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4-7952B3?logo=bootstrap&logoColor=white)
![Status](https://img.shields.io/badge/status-archived-lightgrey)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## Features

- Product table with all products from the API
- Add / edit product form with Joi validation (name, company, type, description, price)
- Delete products
- Client-side routing with React Router

## Tech stack

React 17 (Create React App) · React Router 4 · Axios · Joi · Bootstrap 4 · Font Awesome

## Getting started

```bash
git clone https://github.com/iumer/Frontend.git
cd Frontend
npm install
npm start          # http://localhost:3000
```

The API URLs in `src/service/products.js` point at the original Heroku deployment, which is no longer online. To try it, run the [Backend](https://github.com/iumer/Backend) locally and change those URLs to `http://localhost:<port>/apis/product/...`.

## Project structure

```
src/
├── App.js                   # Routes: /products, /products/:id
├── components/
│   ├── Products.jsx         # Product list page
│   ├── ProductsTable.jsx    # Table of products
│   ├── ProductForm.jsx      # Add / edit form
│   ├── form.jsx, input.jsx  # Reusable form base and input
└── service/
    ├── httpService.js       # Axios instance
    └── products.js          # Product API calls
```

## License

[MIT](LICENSE) © 2020 iUmer Farooq
