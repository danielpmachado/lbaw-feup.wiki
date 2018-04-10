## 1. Relational Schema
 
The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.

Relation schemas are specified in the compact notation:
 
| Relation reference | Relation Compact Notation                                            |
| ------------------ | -------------------------------------------------------------------- |
| R01                | brand(__id__, name NN)                                               |
| R02                | favorite(__id_user__ →  user, __id_product__ →  product)             |
| R03                | model(__id__, name NN, __id_brand__ →  brand)                        |
| R04                | order(__id__, status NN, address NN,contact NN, total_cost>0,payment_method NN, payment_date NN, delivery_date NN,id_user → user) |
| R05                | payment(__id__, __id_order__ →  order, amount, date)                 |
| R06                | product(__id__, name UK NN,description NN, stock >=0,  price> 0, model_id →  model)|
| R07                | product_category(__id__, name NN)                                    |
| R08                | favorite(__id_product__ →  product, __id_order__ →  order)           |
| R09                | review(__id__, score, comment NN, date NN,id_product→  product, id_order →  order)     |
| R10                | single_category(__id_product__ →  product, __id_product_category__ →  product_category)     |
| R11                | user(__id__, email UK NN, name NN, username UK NN, password NN, address, city, permissions NN)|
| R12                | history_product(__id__, date NN, description NN, price NN)           |
| R13                | single_history_product(__id_history_product__ →  history_product, __id_product__ →  product)|
| R14                | featured_product(__id__, date)                                       |
| R15                | single_featured_product(__id_product__ →  product, __id_featured_product__ →  featured_product)|


 
## 2. Domains
 
The specification of additional domains can also be made in a compact form, using the notation:
 
| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today	      | DATE DEFAULT CURRENT_DATE      |
| Priority    | ENUM ('High', 'Medium', 'Low') |
 
 
## 3. Functional Dependencies and schema validation
 
To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.



| **Table R01**   (brand)        | |
| --  |--|
| **Keys**: { id }               |  |
| **Functional Dependencies**    | |
| FD0101          | id → attribute |
| **Normal Form** | BCNF           |
 
| **Table R02**    (favorite)    | |
| ----------------------------- |--|
| **Keys**: {id_user, id_product} ||
| **Functional Dependencies**     ||
| none                            ||
| **Normal Form** | BCNF           |
 
| **Table R03**     (model)                 ||
| ---------------------------------------  |-|
| **Keys**: { id }                          ||
| **Functional Dependencies**               ||
| FD0301          | {id} -> {name, brand_id} |
| **Normal Form** | BCNF                     |
 
| **Table R04**            (order)                ||
|- |-|
| **Keys**: { id}                          ||
| **Functional Dependencies**                     ||
| FD0401          | {id} -> {status, address,contact, total_cost,payment_method, payment_date, delivery_date, id_user} |
| **Normal Form** | BCNF                           |
 
| **Table R05**            (payment)                ||
|- |-|
| **Keys**: { id, id_order}                          ||
| **Functional Dependencies**                     ||
| FD0501          | {id, id_order} -> {method, amount, date}|
| **Normal Form** | BCNF                           |

| **Table R06**            (product)                ||
|- |-|
| **Keys**: {id}                         ||
| **Functional Dependencies**                     ||
| FD0601          | {id} -> {name, description, stock, price, model_id}|
| **Normal Form** | BCNF                           |


| **Table R07**            (product_category)                ||
|- |-|
| **Keys**: {id}                         ||
| **Functional Dependencies**                     ||
| FD0701          | {id} -> {name}|
| **Normal Form** | BCNF                           |

| **Table R08**     (product_order)   ||
|- |-|
| **Keys**: {id_product, id_order}  ||
| **Functional Dependencies**                     ||
| (none)|
| **Normal Form** | BCNF                           |

| **Table R09**    (review)      ||
|- |-|
| **Keys**: {id}                         ||
| **Functional Dependencies**                     ||
| FD0901          | {id} -> {score, comment, date, product_id, user_id}|
| **Normal Form** | BCNF                           |

| **Table R10**    (single_category)      ||
|- |-|
| **Keys**: {id_product, id_product_category}     ||
| **Functional Dependencies**                     ||
| (none)|
| **Normal Form** | BCNF                           |

| **Table R11**    (user)      ||
|- |-|
| **Keys**: {id, email, username}       ||
| **Functional Dependencies**                     ||
| FD01101          |{id} -> {email, name, username, password, address, city, premissions}|
| FD01102          |{email} -> {id, name, username, password, address, city, premissions}|
| FD01103          |{username} -> {id, email, name, password, address, city, premissions}|
| **Normal Form** | BCNF                           |

| **Table R12**    (history_product)      ||
|- |-|
| **Keys**: {id}                         ||
| **Functional Dependencies**                     ||
| FD01201          | {id} -> {date, description, price}|
| **Normal Form** | BCNF                           |

| **Table R13**    (single_history_product)      ||
|- |-|
| **Keys**: {id_history_product, id_product} ||
| **Functional Dependencies**                     ||
| (none)|
| **Normal Form** | BCNF                           |

| **Table R14**    (featured_product)      ||
|- |-|
| **Keys**: {id} ||
| **Functional Dependencies**                     ||
| FD1401|{id} -> {date}|
| **Normal Form** | BCNF                           |

| **Table R15**    (single_featured_product)      ||
|- |-|
| **Keys**: {id_product, id_featured_product}     ||
| **Functional Dependencies**                     ||
| (none)|
| **Normal Form** | BCNF                           |

> If necessary, description of the changes necessary to convert the schema to BCNF.
> Justification of the BCNF.
 
## 4. SQL Code
 
> SQL code necessary to build (and rebuild) the database.
> This code should also be included in the group's github repository as an SQL script, and a link include here.
 