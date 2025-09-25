# E-commerce Store Database
## Overview
This project implements a relational database management system (RDBMS) for an E-commerce Store using MySQL.
It is designed to manage customers, products, categories, suppliers, orders, payments, inventory, reviews, and more.
## The schema ensures:
- Normalization (up to 3NF)
Data integrity via PRIMARY KEY, FOREIGN KEY, and CHECK constraints
## Relationships: One-to-One, One-to-Many, Many-to-Many
Scalability for real-world applications
## Database Schema
- Database Name: ecommerce_store
## Tables:
1. customers → stores customer details (one-to-many with orders, reviews, addresses, carts).
2. categories → product categorization (self-referencing hierarchy for subcategories).
3. products → store product info (linked to categories, suppliers, inventory, order items).
4. product_images → multiple images per product (one-to-many).
5. suppliers → supplier info.
6. product_suppliers → many-to-many relationship between products & suppliers.
7. inventory → tracks stock quantity & location.
8. carts → shopping carts (one per customer).
9. cart_items → items inside carts (many-to-many between carts & products).
10. addresses → multiple addresses per customer.
11. orders → order-level details (customer, billing, shipping, totals).
12. order_items → products in each order (composite key: order_id + product_id).
13. payments → payments for orders.
14. reviews → product reviews by customers.
## Relationships
### One-to-Many
- A customer → many orders
- A product → many reviews
- An order → many order items
### Many-to-Many
- Products ↔ Suppliers (product_suppliers)
- Carts ↔ Products (cart_items)
### One-to-One
- Each order → exactly one billing & shipping address
