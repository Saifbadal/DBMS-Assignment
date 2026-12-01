# CampusBites — Conceptual Data Modelling

## Assignment Overview

This repository contains **DBMS Assignment 1: Building an ERD from Business Requirements**.

| Detail | Description |
|---|---|
| Student | Saif Ali Badal |
| Registration Number | PGCET2701398 |
| Course | DBMS and SQL Laboratory |
| Module | Data Modelling — Conceptual Design |
| Business Case | CampusBites — Food Delivery System |
| Institution | REVA Academy for Corporate Excellence |

## Business Scenario

CampusBites is a food-delivery application for REVA University. Restaurants list menu items, customers place orders and make payments, restaurants prepare orders, and riders may deliver them. Customers may rate delivered orders, promo codes may be applied, and riders may refer other riders.

## Objective

Translate the 15 business rules into a conceptual Entity–Relationship Diagram (ERD), identifying entities, attributes, relationships, cardinalities and participation constraints. This is a conceptual data model, not a physical database schema or SQL implementation.

## Entities

Restaurant, MenuItem, Customer, Address, Order, OrderItem, Rider, Payment, Rating and PromoCode.

## Key ERD Features

- Chen-style notation with entity rectangles and relationship diamonds.
- Cardinality and participation documented in the diagram and report.
- `OrderItem` is a weak entity dependent on `Order`.
- `Contains` is the identifying relationship between `Order` and `OrderItem`.
- The many-to-many relationship between `Order` and `MenuItem` is represented through `OrderItem`.
- The recursive `Rider`–`Rider` referral relationship uses the roles **Referrer** and **Referred Rider**.
- Customer email and Rider licence number are marked unique.
- `OrderItem` records quantity and price at the time of the order.

## Assumptions and Clarifications

The report documents ambiguities rather than silently treating them as confirmed requirements:

- **Rule 2 — Restaurant and MenuItem:** Whether a restaurant can register before adding its menu needs confirmation.
- **Rule 12 — Rider referrals:** A rider may have at most one referrer; the written rule does not limit how many riders one rider may refer, so the diagram models 0..N pending confirmation.
- **Rule 13 — Ratings:** The ERD cannot enforce that a rating is given only after delivery or that only the customer who placed the order may rate it. These require clarification/application-level validation.
- **Rules 8 and 9 — Restaurant consistency:** Confirm whether all items in an order must come from the restaurant preparing that order.
- **Rule 14 — Payment:** Every order is required to have exactly one payment; enforcement of payment existence requires transaction/application logic.

## Repository Contents

```text
DBMS-Assignment/
├── README.md
├── PGCET2701398_SaifAliBadal_ERD.pdf
└── PGCET2701398_SaifAliBadal_ERD.drawio
```

- **PDF report:** 15-rule analysis, ER diagram, validation matrix, limitations, assumptions, owner questions and reflection.
- **Editable diagram:** Open the `.drawio` file in [diagrams.net](https://app.diagrams.net/) to view or edit the ER diagram.

## Submission

The PDF report and editable diagram are the two assignment deliverables. The repository link can be shared in the LMS assignment description as instructed.
