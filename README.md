# 🛒 Amazon E-Commerce SQL Analytics (PostgreSQL)

> End-to-end SQL portfolio project solving 20 real-world e-commerce business problems on a simulated Amazon dataset using advanced PostgreSQL.

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-blue?style=flat-square&logo=postgresql)
![Domain](https://img.shields.io/badge/Domain-E--commerce%20%7C%20Retail-orange?style=flat-square)
![Queries](https://img.shields.io/badge/Business%20Queries-20-success?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

---

## 📌 Project Overview

This project simulates an **Amazon-like e-commerce database** and solves **20 business problems** across:

- 🛍️ Product & Category performance
- 👥 Customer behaviour & CLTV
- 🚚 Shipping delays & delivery providers
- 💳 Payment success rates
- 🏪 Seller performance
- 📦 Inventory stock alerts
- 🔄 Returns & cross-sell opportunities
- 📈 Sales trends (YoY & MoM)

Goal: Demonstrate **strong SQL problem-solving** using CTEs, window functions, `LAG`, `DENSE_RANK`, `RANK`, conditional aggregation, `COALESCE`, subqueries, and more.

---

## 🗃️ Data Model (ER Overview)

All relationships are **one-to-many (parent → child)**:

```text
Category      1 ──< Products          (products.category_id)
Customers     1 ──< Orders            (orders.customer_id)
Sellers       1 ──< Orders            (orders.seller_id)
Orders        1 ──< Order_Items       (order_items.order_id)
Products      1 ──< Order_Items       (order_items.product_id)
Orders        1 ──< Payments          (payments.order_id)
Orders        1 ──< Shipping          (shipping.order_id)
Products      1 ──< Inventory         (inventory.product_id)
