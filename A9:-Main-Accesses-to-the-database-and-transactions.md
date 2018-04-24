# A9: Main accesses to the database and transactions

## 1. Main Accesses

Main accesses to the database.

### 1.1. M01: Authentication and Individual Profile

| SQL101 | Creates a new user in the platform |
| ------------- | ------------------------------------------- |
| Web Resource  | R104 |
```sql
INSERT INTO "user" (email, username, password, address, city, permissions) 
  VALUES ($email, $username, $password, $address, $city, $permissions); 
``` 

### 1.2. M02: Products

| SQL201 | Search products |
| ------------- | ------------------------------------------- |
| Web Resource  | R201 |
```sql
SELECT id, name, description, stock, price FROM product, model 
  WHERE name LIKE %$search% AND product.model_id = $model.id
  ORDER BY name LIMIT 30;
```

### 1.3. M03: Reviews and Wish list

| SQL301 | Review a product |
| ------------- | ------------------------------------------- |
| Web Resource  | R302 |
```sql
INSERT INTO review (id_user, id_product, "date", comment, score) 
  VALUES ($id_user, $id_product, $commentDate, $comment, $score);
```

### 1.4. M04: Purchases

| SQL401 | Retrieve user's purchases |
| ------------- | ------------------------------------------- |
| Web Resource  | R401 |
```sql
SELECT "order".status, "order".address, "order".contact, "order".total_cost, "order".payment_method, "order".delivery_date, "order".payment_date
  FROM "user", "order"
  WHERE "order".id_user = $userId;
```

| SQL402 | User finalizes purchase |
| ------------- | ------------------------------------------- |
| Web Resource  | R404 |
```sql
INSERT INTO “order” (status, address, contact, total_cost, payment_method, id_user, delivery_date, payment_date);
  VALUES (“Wainting for payment”, $address, $contact, $total_cost, “NONE”, $id_user, $delivery_date, $payment_date);

INSERT INTO product_order (id_product, id_order);
  VALUES ($id_product, currval(‘order_id_seq’));
 
```

## 2. Transactions
 
Transactions needed to assure the integrity of the data, with a proper justification.

| T01   | Insert a new order                    |
| --------------- | ----------------------------------- |
| Isolation level | REPEATABLE READ |
| Justification | In order to maintain consistency, it's necessary to use a transaction to ensure that the all the code executes without errors. If an error occurs, a ROLLBACK is issued. The isolation level is Repeatable Read, because, otherwise, we could have 2 people ordering the same product at the same time, causing problems in the stock of that product. |
```sql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

--- Update stock
UPDATE product 
SET stock = stock -1
WHERE id = $product_id;

--- Insert order
INSERT INTO “order” (status, address, contact, total_cost, payment_method, id_user, delivery_date, payment_date);
  VALUES (“Waiting for payment”, $address, $contact, $total_cost, “NONE”, $id_user, $delivery_date, $payment_date);
--- Insert product_order
INSERT INTO product_order (id_product, id_order);
  VALUES ($id_product, currval(‘order_id_seq’));

COMMIT;

```

| T02   | Insert a new featured product |
| --------------- | ----------------------------------- |
| Isolation level | REPEATABLE READ |
| Justification | In order to maintain consistency, it's necessary to use a transaction to ensure that the all the code executes without errors. If an error occurs, a ROLLBACK is issued (when the insertion of a featured_product fails, per example). The isolation level is Repeatable Read, because, otherwise, an update of featured_product_id_seq could happen, due to an insert in the table featured_product committed by a concurrent transaction, and as a result, inconsistent data would be stored. |
```sql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

--Insert featured product
INSERT INTO featured_product (id,date)
  VALUES (current_timestamp);

--Insert single_featured_product
INSERT INTO single_featured_product(id_product,id_featured_product)
  VALUES (currval(‘featured_product_id_seq’),$id_product);

COMMIT;

```
