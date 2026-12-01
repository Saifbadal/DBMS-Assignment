# CampusBites — Conceptual Data Modelling

## Assignment Overview

This repository contains the work for **DBMS Assignment 1: Building an ERD from Business Requirements**.

| Detail | Description |
|---|---|
| Student | Saif Ali Badal |
| Registration Number | PGCET2701398 |
| Course | DBMS and SQL Laboratory |
| Module | Data Modelling — Conceptual Design |
| Business Case | CampusBites — Food Delivery System |
| Institution | REVA University |

## Business Scenario

CampusBites is a food-delivery application for REVA University. Restaurants list menu items, customers place orders and make payments, restaurants prepare orders, and riders may deliver them. Customers may rate delivered orders, promo codes may be applied to orders, and riders may refer other riders.

## Objective

The objective of this assignment is to translate the 15 written business rules into a **conceptual Entity–Relationship Diagram (ERD)**. The model identifies the entities, attributes, relationships, cardinalities, and participation constraints described in the business requirements.

This submission is a conceptual data model. It is not a physical database schema and does not include SQL table creation or database implementation.

## Entities

The ERD contains the following 10 entities:

1. Restaurant
2. MenuItem
3. Customer
4. Address
5. Order
6. OrderItem
7. Rider
8. Payment
9. Rating
10. PromoCode

## Key ERD Features

- Chen-style notation: rectangles for entities, ovals for attributes, and diamonds for relationships.
- Cardinality and participation are shown on the relationships.
- `OrderItem` is represented as a weak entity because it cannot exist without an `Order`.
- `Contains` is represented as the identifying relationship between `Order` and `OrderItem`.
- The many-to-many relationship between `Order` and `MenuItem` is shown through `OrderItem`.
- The recursive `Rider`–`Rider` referral relationship includes the roles **Referring Rider** and **Referred Rider**.
- The unique Customer email and Rider licence number are indicated in the ERD.
- `OrderItem` records `Quantity` and `Price_At_That_Time`.

## Assumptions and ERD Limitations

The business description leaves some details open. The assignment report records these as assumptions or questions for the owner rather than treating them as confirmed requirements.

- **Rule 2 — Restaurant and MenuItem:** The phrase “offers many menu items” is interpreted as requiring a restaurant to offer at least one menu item. Whether a restaurant can register before adding its menu needs confirmation.
- **Rule 12 — Rider referrals:** The referral relationship is provisionally modelled as 1:1. The owner needs to confirm whether one rider can refer multiple riders.
- **Rule 13 — Ratings:** The ERD shows the Customer–Rating and Order–Rating relationships. The condition that a rating can be submitted only after delivery requires validation outside the basic ERD. The owner should also clarify whether only the customer who placed the order may rate it.
- **Rule 14 — Payment:** Every Order is modelled as having exactly one Payment. Whether each Payment must belong to exactly one Order needs confirmation.

## Repository Contents

```text
DBMS-Assignment/
├── README.md
├── PGCET2701398_SaifAliBadal_ERD.pdf
└── PGCET2701398_SaifAliBadal_ERD.drawio
```

- **`PGCET2701398_SaifAliBadal_ERD.pdf`** — Assignment report containing the business-rule analysis, ERD, validation matrix, owner questions, and reflection.
- **`PGCET2701398_SaifAliBadal_ERD.drawio`** — Editable conceptual ER diagram.

## Viewing the Editable Diagram

Open the `.drawio` file using [diagrams.net](https://app.diagrams.net/). The diagram can be viewed and edited there.

## Submission

Submit the PDF report and editable ERD as required by the assignment instructions. Share this repository link in the LMS assignment description if requested.
