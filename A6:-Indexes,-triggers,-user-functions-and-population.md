
## 1. Database Workload
 
A study of the predicted system load (database load), organized in subsections.
 
### 1.1. Tuple Estimation
 
Estimate of tuples at each relation.
 
 
| Relation reference | Relation Name           | Order of magnitude        | Estimated growth |
| ------------------ | ----------------------- | ------------------------- | ---------------- |
| R01                | brand                   | thousands                 | units per year   |
| R02                | favorite                | thousands                 | dozens per day   |
| R03                | featured_product        | tens                      | dozens per month |
| R04                | history_product         | thousands                 | dozens per month |
| R05                | model                   | thousands                 | dozens per month |
| R06                | order                   | thousands                 | dozens per day   |
| R07                | payment                 | thousands                 | dozens per day   |
| R08                | product                 | thousands                 | dozens per month |
| R09                | product_category        | thousands                 | units per month  |
| R10                | product_order           | thousands                 | dozens per day   |
| R11                | review                  | thousands                 | dozens per day   |
| R12                | single_category         | thousands                 | dozens per month |
| R13                | single_featured_product | tens                      | dozens per month |
| R14                | single_history_product  | thousands                 | dozens per month |
| R15                | user                    | tens                      | units per day    |

 
### 1.2. Frequent Queries
 
|||
| ----------------- | -------------------------------------- |
| Query reference   | SELECT01                               |
| Query description | User’s profile |
| Query frequency   | hundreads per day                    |
```sql
SELECT name, email, address, city 
  FROM "user" 
  WHERE "user".id = $userId;
```

|||
| ----------------- | -------------------------------------- |
| Query reference   | SELECT02                               |
| Query description | My favorites |
| Query frequency   | dozens per day                   |
```sql
SELECT product.id, product.name, product.description, 
       product.stock, product.price, product.model_id
  FROM product, favorite
  WHERE favorite.id_user = $userId AND favorite.id_product = product.id;
```

 |||
| ----------------- | -------------------------------------- |
| Query reference   | SELECT03                             |
| Query description |  Search|
| Query frequency   | hundreads per day                 |
```sql
SELECT id, name, description, stock, price FROM product, model 
  WHERE name LIKE %$search% 
  AND product.model_id = $model.id
ORDER BY name LIMIT 30
```

 |||
| ----------------- | -------------------------------------- |
| Query reference   | SELECT04                             |
| Query description |  Featured products|
| Query frequency   | hundreads per day                 |
```sql
SELECT product.id, product.name, product.description, 
       product.stock, product.price, product.model_id
  FROM product, single_featured_product
  WHERE single_featured_product.id_product = product.id
```

 |||
| ----------------- | -------------------------------------- |
| Query reference   | SELECT05                             |
| Query description |  Product history              |
| Query frequency   | hundreads per day                 |
```sql
SELECT history_product.date, history_product.description, history_product.price
  FROM product, single_history_product, history_product
  WHERE single_history_product.id_history_product = history_product.id                   
  AND product.id = single_history_product.id_product
```

 |||
| ----------------- | -------------------------------------- |
| Query reference   | SELECT06                             |
| Query description | Order history             |
| Query frequency   | hundreads per day                 |
```sql
SELECT order.status, order.address, order.contact, order.total_cost, 
       order.payment_method, order.delivery_date, order.payment_date
  FROM “user”, “order”
  WHERE order.id_user = $userId  
```


 
### 1.3. Frequent Updates
 
 |||
| ----------------- | -------------------------------------- |
| Query reference   | UPDATE01                  |
| Query description | Update user information            |
| Query frequency   | hundreads per month                |
```sql
UPDATE "user"
  SET email = $email, name = $email, address = $address, city = $city
  WHERE id = $id;
```          

 |||
| ----------------- | -------------------------------------- |
| Query reference   | UPDATE02                  |
| Query description | Update review           |
| Query frequency   | dozens per month               |
```sql
UPDATE review
  SET score = $score, comment = $comment, date = $date
  WHERE id = $id;
```                                         
 

 |||
| ----------------- | -------------------------------------- |
| Query reference   | UPDATE03                 |
| Query description | Update product           |
| Query frequency   | dozens per month               |
```sql
UPDATE product
  SET price = $price, stock= $stock, description = $description
  WHERE id = $id;
```      
 
 |||
| ----------------- | -------------------------------------- |
| Query reference   | INSERT01                 |
| Query description | New user registered          |
| Query frequency   | dozens per month               |
```sql
INSERT INTO "user" (email, name, password, address, city, permissions) 
  VALUES ($email, $name, $password, $address, $city, $permissions);
```      

 |||
| ----------------- | -------------------------------------- |
| Query reference   | INSERT02                 |
| Query description | Create a new product      |
| Query frequency   | dozens per month               |
```sql
INSERT INTO product (name, description, stock, price, model_id) 
  VALUES ($name, $description, $stock, $stock, $model_id);
```      

 |||
| ----------------- | -------------------------------------- |
| Query reference   | INSERT03                 |
| Query description | Create a new review      |
| Query frequency   | dozens per month               |
```sql
INSERT INTO review (id_user, id_product, "date", comment, score) 
  VALUES ($id_user, $id_product, $commentDate, $comment, $score);
```      

 |||
| ----------------- | -------------------------------------- |
| Query reference   | INSERT05                 |
| Query description | Create a new favorite    |
| Query frequency   | dozens per month               |
```sql
INSERT INTO favorite (id_user, id_product, addition_date) 
  VALUES ($id_user, $id_product, $addition_date);
```     

 |||
| ----------------- | -------------------------------------- |
| Query reference   | DELETE01                 |
| Query description | Delete a new review   |
| Query frequency   | dozens per month               |
```sql
DELETE FROM review 
  WHERE id = $id;
```     

 |||
| ----------------- | -------------------------------------- |
| Query reference   | DELETE02                 |
| Query description | Delete a product |
| Query frequency   | dozens per month               |
```sql
DELETE FROM product 
  WHERE id = $id;
```    


## 2. Proposed Indices
 
### 2.1. Performance Indices

|||
| --------------- | -------------------------------------- |
| Index reference | IDX01                                  |
| Related queries | SELECT01                               |
| Index relation  | user    |
| Index attribute | email   |
| Index type      | Hash             |
| Cardinality     | High |
| Clustering      | No         |
| Justification   | Query SELECT01 has to be fast as it is executed many times; doesn't need range query support; cardinality is high because email is an unique key; it's not a good candidate for clustering.   |
```sql
DELETE FROM product 
  WHERE id = $id;
```   

|||
| --------------- | -------------------------------------- |
| Index reference | IDX02                                  |
| Related queries | SELECT06                              |
| Index relation  | order|
| Index attribute | delivery_date|
| Index type      | B-tree|
| Cardinality     | Medium|
| Clustering      | Yes|
| Justification   | To allow searching items by delivery range faster; It's clustered to allow for quick range queries; cardinality is medium.   |
```sql
CREATE INDEX order_delivery_date ON “order” USING btree (delivery_date);
```  
 
 
### 2.2. Full-text Search Indices 

|||
| --------------- | -------------------------------------- |
| Index reference | IDX03                                  |
| Related queries | SELECT03                              |
| Index relation  | product|
| Index attribute | email|
| Index type      | GiST|
| Clustering      | No|
| Justification   | To improve the performance of full text searches while searching for products; GiST because it's better for dynamic data.  |
```sql
CREATE INDEX search_idx ON product USING GIST (to_tsvector('english', name));
```                                           
 
 
## 3. Triggers
 

|||
|--|--|
| Trigger reference   | TRIGGER01                                                               |
| Trigger description | One review per user |
```sql
CREATE FUNCTION review_product() RETURNS TRIGGER AS
$BODY$
BEGIN
  IF EXISTS (SELECT * FROM review WHERE NEW.id_user = id_user AND NEW.id_product = id_product) THEN
    RAISE EXCEPTION 'An user can only make one review per product';
  END IF;
  RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER review_product
  BEFORE INSERT ON review
 FOR EACH ROW
    EXECUTE PROCEDURE review_product();
 ```

|||
|--|--|
| Trigger reference   | TRIGGER02                                                               |
| Trigger description | Valid delivery date |
```sql
CREATE FUNCTION delivey_date() RETURNS TRIGGER AS
$BODY$
BEGIN
  IF EXISTS (SELECT * FROM review WHERE NEW.delivery_date <= CURRENT_TIMESTAMP) THEN
    RAISE EXCEPTION 'The delivery date must be after the actual date';
  END IF;
  RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER delivery_date
  BEFORE INSERT ON “order”
  FOR EACH ROW
    EXECUTE PROCEDURE delivey_date();
 ```

|||
|--|--|
| Trigger reference   | TRIGGER03                                                             |
| Trigger description | New featured product |
```sql
CREATE FUNCTION insert_single_featured_product() RETURNS TRIGGER AS
$BODY$
BEGIN
  INSERT INTO single_featured_product (id_product, id_featured_product)
SELECT NEW.id, date FROM featured_product WHERE NEW.id = featured_product.id;
  RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER insert_single_featured_product
  AFTER INSERT ON featured_product 
  FOR EACH ROW
    EXECUTE PROCEDURE insert_single_featured_product();
 ```


## 4. Complete SQL Code
 
> The database script must also include the SQL to populate a database with test data with an amount of tuples suitable for testing and with plausible values for the fields of the database.
> This code should also be included in the group's github repository as an SQL script, and a link include here.
 
 
## Revision history
 
Changes made to the first submission:
1. Item 1
1. Item 2
 
***
 
GROUP17xx, xx/xx/2018
 
> Group member 1 name, email
> Group member 2 name, email