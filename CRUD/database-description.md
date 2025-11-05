## POS Database Description

This contains the docs on the roles, relationships, descriptions to bring clarity

- Link to the DB Entity-Relationship Diagram [link](https://app.eraser.io/workspace/KiwSBuHQFKW3zvTylDfh?origin=share)

## Table of contents

- [Table Overview](#tables-overview)
- [Table Details](#tables-details)
 - [Table: `Audit`](#table-audit)
 - [Table: `Roles`](#table-roles)
 - [Table: `Customer`](#table-customer)
 - [Table: `Products`](#table-products)
 - [Table: `Category`](#table-category)
 - [Table: `Sales`](#table-sales)
 - [Table: `Sales_Items`](#table-items)
 - [Table: `Supplier`](#table-supplier)
 - [Table: `Purchases`](#table-purchases)
 - [Table: `Purchase Items`](#table-purchase_items)
 - [Table: `Reports`](#table-reports)
 - [Table: `Payments`](#table-payments)

### Tables Overview

| Table Name                                     | Description                                                                           |
|------------------------------------------------|---------------------------------------------------------------------------------------|
| `User`                                         | List of user                                                                          |
| `Roles`                                        | List of user                                                                          |
| `Customers `                                   | List of user                                                                          |
| `Products `                                    | List of user                                                                          |
| `Category`                                     | List of user                                                                          |
| `Sales`                                        | List of user                                                                          |
| `Sales Items`                                  | List of user                                                                          |
| `Supplier`                                     | List of user                                                                          |
| `Purchases`                                    | List of user                                                                          |
| `Purchase Items`                               | List of user                                                                          |
| `Reports`                                      | List of user                                                                          |
| `Audits`                                       | List of user                                                                          |
| `Payments`                                     | List of user                                                                          |

## Table Details

### Table `Roles`
A role can be an admin, worker, (any preferable roles can be created ). 

- role_id
- role_name
- role_description
- are the timestamps necessary for this table ?

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `role_id`              | `integer`             | No   | Primary |                       | auto_increment |
| `role_name`            | `text`                | No   | unique  |                       |                |
| `role_decription`      | `text`                | Yes  |         | Null                  |                |
| `permissions`          | `text(json)`          | Yes  |         | Null                  |                |
| `created_at`           | `datetime`            | No   |         | current_timestamp     |                |
| `updated_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |

### Table `User` 
 A user is the POS user, it can be an admin, worker in the company ..etc. This role is linked to the Role table 

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `user_id`              | `integer`             | No   | Primary |                       | auto_increment |
| `username`             | `text`                | No   | Unique  |                       |                |
| `password_hash`        | `text`                | No   | Unique  |                       |                |
| `first name`           | `text`                | No   |         |                       |                |
| `last name`            | `text`                | No   |         |                       |                |
| `email  `              | `text`                |      | Unique  |                       |                |
| `role_id`              | `integer`             | No   | Foreign |                       |                |
| `is_active`            | `boolean`             |      |         | true                  |                |
| `last_login`           | `datetime`            | No   |         | 0000-00-00 00:00:00   |                |
| `is_active`            | `bool`                |      |         |                       |                |
| `created_at`           | `datetime`            | No   |         | current_timestamp     |                |
| `updated_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |

Users Table with Fields below
- user_id
- username 
- first name
- last name
- role_id - FK
- email

### Table `Category` 
category of products sold
- category_id
- category
- category code
- Description

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `category_id`          | `integer`             |      | Primary |                       | auto_increment |
| `category_name`        | `text`                |      | Unique  |                       |                |
| `category_code`        | `text`                |      | Unique  |                       |                |
| `description`          | `text`                |      |         |                       |                |
| `created_at`           | `datetime`            | No   |         | current_timestamp     |                |
| `updated_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |

### Table `Supplier`
* supplier_id PK
* Company Name
* Name 
* Email
* Phone No.
* TIN 

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `supplier_id`          | `integer`             |      | Primary |                       | auto_increment |
| `company_name`         | `text`                | No   |         |                       |                |
| `contact_name`         | `text`                |      |         |                       |                |
| `email`                | `text`                |      |         |                       |                |
| `phone_number`         | `text`                | No   |         |                       |                |
| `tax_identification_no`| `text`                |      |         |                       |                |
| `is_active`            | `boolean`             |      |         |                       |                |
| `created_at`           | `datetime`            | No   |         | current_timestamp     |                |
| `updated_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |

### Table `Products`
product/service offered by the business

- product_id
- product_name
- product_code
- barcode
- category_id
- supplier_id
- image_url 
- description
- unit purchase price
- unit selling price
- current stock
- reorder level
- product type
- tax rate
- is_taxable
- is_active
- created_at
- updated_at
- deleted_at

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `product_id`           | `integer`             |      | Primary |                       | auto_increment |
| `product_name`         | `text`                | No   |         |                       |                |
| `product_code`         | `text`                |      |         |                       |                |
| `barcode`              | `text`                |      | Unique  |                       |                |
| `supplier_id`          | `integer`             |      |         |                       |                |
| `image_url`            | `integer`             |      |         |                       |                |
| `description`          | `text`                |      |         |                       |                |
| `unit_purchase_price`  | `numeric`             | No   |         | 0.00                  |                |
| `unit_selling_price`   | `numeric`             | No   |         |                       |                |
| `current_stock`        | `integer`             |      |         | 0                     |                |
| `reorder_level`        | `integer`             |      |         | 10                    |                |
| `product_type`         | `text`                |      |         | goods                 |                |
| `tax_rate`             | `numeric`             |      |         | 15.00                 |                |
| `is_taxable`           | `boolean`             |      |         | true                  |                |
| `is_active`            | `boolean`             |      |         | true                  |                |
| `created_at`           | `datetime`            | No   |         | current_timestamp     |                |
| `updated_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |
| `deleted_at`           | `datetime`            |      |         | 0000-00-00 00:00:00   |                |


### Table `Sales`
- sale_id
- date
- customer_id - FK
- product_id - FK
- quantity
- total
- Paid ?
- Status ?
- unit_price
- discount
- subtotal
- tax_amount
- change_given
- payment method
- discount_amount
- invoice_number
- created_at
- updated_at

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `sales_id`             | `integer`             |      | Primary |                       | auto_increment |
| `invoice_number`       | `text`                | No   | Unique  |                       |                |
| `sales_date`           | `datetime`            |      |         | current_timestamp     |                |
| `customer_id`          | `integer`             |      |         |                       |                |
| `biller_id`            | `integer`             |      |         |                       |                |
| `subtotal`             | `numeric`             |      |         |                       |                |
| `discount_amount`      | `numeric`             |      |         | 0.00                  |                |
| `tax_amount`           | `numeric`             | No   |         | 0.00                  |                |
| `grand_total`          | `numeric`             | No   |         |                       |                |
| `amount_paid`          | `numeric`             |      |         |                       |                |
| `change_given`         | `numeric`             |      |         | 0.00                  |                |
| `payment_status`       | `text`                |      |         | pending               |                |
| `sales_status`         | `text`                |      |         | on_hold               |                |
| `payment_method`       | `text`                |      |         | cash                  |                |
| `momo_reference`       | `text`                |      |         |                       |                |
| `notes`                | `text`                |      |         |                       |                |
| `created_at`           | `datetime`            |      |         | current_timestamp     |                |
| `updated_at`           | `datetime`            |      |         | 0000-00-00 00:00:00   | via trigger    |

### Table `Sales_Items`
* sale_item_id
* sale_id (FK)
* product_id (FK)
* quantity
* unit_price
* discount
* subtotal
* tax_amount

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `sales_item_id`        | `integer`             |      | Primary |                       | auto_increment |
| `sales_id`             | `integer`             | No   |         |                       |                |
| `product_id`           | `integer`             | No   |         | current_timestamp     |                |
| `quantity`             | `numeric`             | No   |         |                       |                |
| `unit_price`           | `numeric`             | No   |         |                       |                |
| `discount_amount`      | `numeric`             |      |         | 0.00                  |                |
| `tax_rate`             | `numeric`             |      |         | 15.00                 |                |
| `tax_amount`           | `numeric`             | No   |         | 0.00                  |                |
| `subtotal`             | `numeric`             | No   |         |                       |                |
| `line_total`           | `numeric`             |      |         |                       |                |
| `created_at`           | `datetime`            |      |         | current_timestamp     |                |
| `updated_at`           | `datetime`            |      |         | 0000-00-00 00:00:00   | via trigger    |

### Table `Purchases`
* purchase_id PK
* purchase_date
* supplier_id - FK
* supplier_invoice_number
* created_by
* subtotal
* tax_amount
* grand_total
* amount_paid
* balance
* payment_status
* purchase_status
* expected_delivery_date
* received_date
* notes
* created_at
* updated_at

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `purchase_id`          | `integer`             |      | Primary |                       | auto_increment |
| `purchase_date`        | `datetime`            |      |         | current_timestamp     |                |
| `supplier_id`          | `integer`             | No   |         |                       |                |
| `supplier_invoice_no`  | `text`                |      |         |                       |                |
| `created_by`           | `integer`             | No   |         |                       |                |
| `subtotal`             | `numeric`             |      |         | 0.00                  |                |
| `tax_amount`           | `real`                |      |         | 0.00                  |                |
| `grand_total`          | `numeric`             | No   |         |                       |                |
| `amount_paid`          | `real`                |      |         |                       |                |
| `balance`              | `numeric`             |      |         |                       |                |
| `payment_status`       | `text`                | No   |         |                       |                |
| `purchase_status`      | `text`                | No   |         |                       |                |
|`expected_delivery_date`| `datetime`            |      |         | 0000-00-00 00:00:00   |                |
| `date_received`        | `datetime`            |      |         | 0000-00-00 00:00:00   |                |
| `notes`                | `text`                |      |         |                       |                |
| `created_at`           | `datetime`            |      |         | current_timestamp     |                |
| `updated_at`           | `datetime`            |      |         | 0000-00-00 00:00:00   | via trigger    |


### Table `Purchase_Items`
* purchase_item_id PK
* purchase_id (FK)
* product_id (FK)
* quantity
* unit_cost
* subtotal
* created_at
* updated_at

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `purchase_item_id`     | `integer`             | No   | Primary |                       | auto_increment |
| `purchase_id`          | `integer`             | No   |         |                       |                |
| `product_id`           | `intger`              | No   |         |                       |                |
| `quantity`             | `numeric`             | No   |         |                       |                |
| `unit_cost`            | `numeric`             | No   |         |                       |                |
| `subtotal`             | `numeric`             | No   |         |                       |                |
| `created_at`           | `datetime`            |      |         | current_timestamp     |                |
| `updated_at`           | `datetime`            |      |         | 0000-00-00 00:00:00   | via trigger    |


### Table `Audit`
- audit_id
- user_id
- action
- created_at

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `audit_id`             | `integer`             |      | Primary |                       | auto_increment |
| `user_id`              | `integer`             |      |         |                       |                |
| `action`               | `text`                | No   |         |                       |                |
| `created_at`           | `datetime`            |      |         | current_timestamp     |                |

### Table `Reports`
* report_id
* report_type
* report_title
* generated_by
* start_date
* end_date
* filters
* file_path
* file_format
* status
* created_at

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `report_id`            | `integer`             |      | Primary |                       | auto_increment |
| `report_type`          | `text`                | No   |         | custom                |                |
| `report_title`         | `text`                | No   |         |                       |                |
| `generated_by`         | `integer`             | No   |         |                       |                |
| `start_date`           | `date`                |      |         |                       |                |
| `end_date`             | `date`                |      |         |                       |                |
| `filters`              | `text`                |      |         |                       |                |
| `file_path`            | `text`                |      |         |                       |                |
| `file_format`          | `text`                | No   |         | pdf                   |                |
| `status`               | `date`                | No   |         | pending               |                |
| `created_at`           | `datetime`            |      |         | current_timestamp     |                |

### Table `Payments`
* payment_id
* transaction_type
* reference_type
* reference_id (sale_id or purchase_id)
* amount
* payment_method (cash, momo, card, bank_transfer)
* payment_date
* ref number

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `user_id`              | `bigint(20) unsigned` |      | Primary | Null                  | auto_increment |
| `username`             | `bigint(20) unsigned` |      | Primary | Null                  | auto_increment |
| `first name`           | `bigint(20) unsigned` |      | Primary | Null                  | auto_increment |
| `last name`            | `bigint(20) unsigned` |      | Primary | Null                  | auto_increment |
| `role_id`              | `bigint(20) unsigned` |      | Primary | Null                  | auto_increment |
| `email`                | `bigint(20) unsigned` |      | Primary | Null                  | auto_increment |


