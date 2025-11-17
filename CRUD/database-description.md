## POS Database Description

This contains the docs on the roles, relationships, descriptions to bring clarity. Note that this is a Sqlite Database, So the types used are different from MySql, Postgresql 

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
| `User`                                         | To be Added                                                                           |
| `Roles`                                        | To be Added                                                                           |
| `Customers `                                   | To be Added                                                                           |
| `Products `                                    | To be Added                                                                           |
| `Category`                                     | To be Added                                                                           |
| `Sales`                                        | To be Added                                                                           |
| `Sales Items`                                  | To be Added                                                                           |
| `Supplier`                                     | To be Added                                                                           |
| `Purchases`                                    | To be Added                                                                           |
| `Purchase Items`                               | To be Added                                                                           |
| `Reports`                                      | To be Added                                                                           |
| `Audits`                                       | To be Added                                                                           |
| `Payments`                                     | To be Added                                                                           |

## Table Details

### Table `Roles`
A role can be an admin, worker, (any preferable roles can be created ). 

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `role_id`              | `integer`             | No   | Primary |                       | auto_increment |
| `role_name`            | `text`                | No   | unique  |                       |                |
| `role_description`     | `text`                | Yes  |         | Null                  |                |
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
| `email`                | `text`                |      | Unique  |                       |                |
| `role_name`            | `integer`             | No   | Foreign |                       |                |
| `is_active`            | `boolean`             |      |         | true                  |                |
| `last_login`           | `datetime`            |      |         | 0000-00-00 00:00:00   |                |
| `is_active`            | `bool`                |      |         |                       |                |
| `created_at`           | `datetime`            | No   |         | current_timestamp     |                |
| `updated_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |

### Table `Clients` 
A customer is the POS customer, it can be a walk-in customer, or a business. 

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `client_id`            | `integer`             | No   | Primary |                       | auto_increment |
| `first name`           | `text`                | No   |         |                       |                |
| `last name`            | `text`                | No   |         |                       |                |
| `phone number`         | `text`                |      |         |                       |                |
| `email`                | `text`                | No   | Unique  |                       |                |
| `tin`                  | `text`                | No   |         |                       |                |
| `client_type`          | `text`                | No   |         | individual            |                |
| `business name`        | `text`                | No   |         |                       |                |
| `business address`     | `text`                | No   |         |                       |                |
| `business type`        | `text`                | No   |         | customer              |                |
| `is_active`            | `boolean`             |      |         | true                  |                |
| `created_at`           | `datetime`            | No   |         | current_timestamp     |                |
| `updated_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |
| `deleted_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |

### Table `Category` 

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `category_id`          | `integer`             |      | Primary |                       | auto_increment |
| `category_name`        | `text`                |      | Unique  |                       |                |
| `category_code`        | `text`                |      | Unique  |                       |                |
| `description`          | `text`                |      |         |                       |                |
| `created_at`           | `datetime`            | No   |         | current_timestamp     |                |
| `updated_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |

### Table `Supplier`

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `supplier_id`          | `integer`             |      | Primary |                       | auto_increment |
| `company_name`         | `text`                | No   |         |                       |                |
| `contact_name`         | `text`                |      |         |                       |                |
| `email`                | `text`                |      |         |                       |                |
| `phone_number`         | `text`                | No   |         |                       |                |
| `tax_identification_no`| `text`                |      |         |                       |                |
| `address`              | `text`                |      |         |                       |                |
| `is_active`            | `boolean`             |      |         |                       |                |
| `created_at`           | `datetime`            | No   |         | current_timestamp     |                |
| `updated_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |

### Table `Products`

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `product_id`           | `integer`             |      | Primary |                       | auto_increment |
| `product_name`         | `text`                | No   |         |                       |                |
| `product_code`         | `text`                |      |         |                       |                |
| `barcode`              | `text`                |      | Unique  |                       |                |
| `category_id`          | `integer`             |      |         |                       |                |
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
| `is_tax_inclusive`     | `boolean`             |      |         | true                  |                |
| `is_active`            | `boolean`             |      |         | true                  |                |
| `created_at`           | `datetime`            | No   |         | current_timestamp     |                |
| `updated_at`           | `datetime`            | No   |         | 0000-00-00 00:00:00   | via trigger    |
| `deleted_at`           | `datetime`            |      |         | 0000-00-00 00:00:00   |                |


### Table `Sales`

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `sale_id`              | `integer`             |      | Primary |                       | auto_increment |
| `invoice_number`       | `text`                | No   | Unique  |                       |                |
| `sales_date`           | `datetime`            |      |         | current_timestamp     |                |
| `client_id`            | `integer`             |      |         |                       |                |
| `biller_id`            | `integer`             |      |         |                       |                |
| `subtotal`             | `numeric`             |      |         |                       |                |
| `discount_amount`      | `numeric`             |      |         | 0.00                  |                |
| `tax_amount`           | `numeric`             | No   |         | 0.00                  |                |
| `grand_total`          | `numeric`             | No   |         |                       |                |
| `amount_paid`          | `numeric`             |      |         |                       |                |
| `change_given`         | `numeric`             |      |         | 0.00                  |                |
| `sale_status`          | `text`                |      |         | on_hold               |                |
| `payment_method`       | `text`                |      |         | cash                  |                |
| `momo_reference`       | `text`                |      |         |                       |                |
| `notes`                | `text`                |      |         |                       |                |
| `created_at`           | `datetime`            |      |         | current_timestamp     |                |
| `updated_at`           | `datetime`            |      |         | 0000-00-00 00:00:00   | via trigger    |

### Table `Sales_Items`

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
| `total_levies`         | `numeric`             | No   |         |`unit-price` - 0.005   |                |
| `subtotal`             | `numeric`             | No   |         |                       |                |
| `line_total`           | `numeric`             |      |         |                       |                |
| `created_at`           | `datetime`            |      |         | current_timestamp     |                |
| `updated_at`           | `datetime`            |      |         | 0000-00-00 00:00:00   | via trigger    |

### Table `Purchases`

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `purchase_id`          | `integer`             |      | Primary |                       | auto_increment |
| `purchase_date`        | `datetime`            |      |         | current_timestamp     |                |
| `supplier_id`          | `integer`             | No   |         |                       |                |
| `purchase_invoice`     | `text`                |      |         |                       |                |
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

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `purchase_item_id`     | `integer`             | No   | Primary |                       | auto_increment |
| `purchase_id`          | `integer`             | No   |         |                       |                |
| `product_id`           | `intger`              | No   |         |                       |                |
| `quantity`             | `numeric`             | No   |         |                       |                |
| `unit_cost`            | `numeric`             | No   |         |                       |                |
| `subtotal`             | `numeric`             | No   |         |                       |                |
| `created_at`           | `datetime`            |      |         | current_timestamp     |                |


### Table `Payments`

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `payment_id`           | `integer`             |      | Primary |                       | auto_increment |
| `payment_date`         | `datetime`            |      |         | Null                  |                |
| `transaction type`     | `text`                |      |         | current_timestamp     |                |
| `reference_id`         | `integer`             |      |         |                       |                |
| `amount`               | `float`               |      |         |                       |                |
| `payment_method`       | `text`                |      |         |                       |                |
| `payment_reference`    | `text`                |      |         |                       |                |
| `momo_provider`        | `text`                |      |         |                       |                |
| `momo_number`          | `text`                |      |         |                       |                |
| `notes`                | `text`                |      |         |                       |                |
| `processed_by`         | `text`                |      |         |                       |                |
| `created_at`           | `datetime`            |      |         |                       |                |


### Table `Audit`

| Field                  | Type                  | Null | Key     | Default               | Extra          |
|------------------------|-----------------------|------|---------|-----------------------|----------------|
| `audit_id`             | `integer`             |      | Primary |                       | auto_increment |
| `user_id`              | `integer`             |      |         |                       |                |
| `action`               | `text`                | No   |         |                       |                |
| `description`          | `text`                | No   |         |                       |                |
| `table_name`           | `text`                | No   |         |                       |                |
| `created_at`           | `datetime`            |      |         | current_timestamp     |                |

### Table `Reports`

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
