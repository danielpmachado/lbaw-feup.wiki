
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
| --------------- | -------------------------------------- |
| Justification   | Query SELECT01 has to be fast as it is executed many times; doesn't need range query support; cardinality is high because email is an unique key; it's not a good candidate for clustering.   |
```sql
DELETE FROM product 
  WHERE id = $id;
```   
 
 
### 2.2. Full-text Search Indices 
 
> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.
 
| --------------- | -------------------------------------- |
| Index reference | IDX01                                  |
| Related queries | SELECT01, ...                          |
| Index relation  | Relation where the index is applied    |
| Index attribute | Attribute where the index is applied   |
| Index type      | B-tree, Hash, GiST or GIN              |
| Clustering      | Clustering of the index                |
| --------------- | -------------------------------------- |
| Justification   | Justification for the proposed index   |
| --------------- | -------------------------------------- |
| SQL code                                                 |
 
 
## 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.
 
| Trigger reference   | TRIGGER01                                                               |
| Trigger description | Trigger description, including reference to the business rules involved |
| ------------------- | ----------------------------------------------------------------------- |
| SQL code                                                                                      |
 
 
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