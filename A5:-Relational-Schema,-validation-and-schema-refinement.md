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


 
## 4. SQL Code
 
https://github.com/dolfander/LBAW-53/blob/master/database/dump.sql


```sql
-- Tables
DROP TABLE IF EXISTS brand CASCADE;



DROP TABLE IF EXISTS favorite CASCADE;



DROP TABLE IF EXISTS model CASCADE;



DROP TABLE IF EXISTS "order" CASCADE;



DROP TABLE IF EXISTS payment CASCADE;



DROP TABLE IF EXISTS product CASCADE;



DROP TABLE IF EXISTS "user" CASCADE;



DROP TABLE IF EXISTS history_product CASCADE;



DROP TABLE IF EXISTS product_category CASCADE;



DROP TABLE IF EXISTS single_category CASCADE;



DROP TABLE IF EXISTS product_order CASCADE;



DROP TABLE IF EXISTS featured_product CASCADE;



DROP TABLE IF EXISTS review CASCADE;



DROP TABLE IF EXISTS single_history_product CASCADE;



DROP TABLE IF EXISTS single_featured_product CASCADE;























CREATE TABLE brand (



id SERIAL,



name text NOT NULL



);








CREATE TABLE favorite (



id_user integer,



id_product integer,



addition_date timestamp with time zone



);













CREATE TABLE model (



id SERIAL,



name text,



id_brand integer



);








CREATE TABLE "order" (



status text NOT NULL,



address text NOT NULL,



contact text NOT NULL,



total_cost real,



payment_method text NOT NULL,



id_user integer,



id SERIAL,



delivery_date timestamp with time zone,



payment_date timestamp with time zone NOT NULL,



CONSTRAINT total_cost_positive CHECK ((total_cost > 0))



);








CREATE TABLE payment (



id SERIAL,



id_order integer,



method text,



amount real,



date timestamp with time zone



);








CREATE TABLE product (



id SERIAL,



name text NOT NULL,



description text NOT NULL,



stock integer,



price real,



id_model integer,



CONSTRAINT stock_positive CHECK ((stock >= 0)),



CONSTRAINT price_positive CHECK ((price > 0))



);













CREATE TABLE product_category (



id SERIAL,



name text NOT NULL



);













CREATE TABLE product_order (



id_product integer,



id_order integer



);













CREATE TABLE review (



id SERIAL,



score real,



comment text NOT NULL,



date timestamp with time zone NOT NULL,



id_product integer,



id_user integer



);













CREATE TABLE single_category (



id_product integer,



id_product_category integer



);













CREATE TABLE "user" (



id SERIAL,



email text NOT NULL,



name text NOT NULL,



password text NOT NULL,



address text,



city text,



permissions text NOT NULL



);













CREATE TABLE history_product (



id SERIAL,



date date NOT NULL,



description text NOT NULL,



price real NOT NULL



);













CREATE TABLE single_history_product (



id_history_product integer,



id_product integer



);








CREATE TABLE featured_product (



id SERIAL,



date date



);








CREATE TABLE single_featured_product (



id_product integer,



id_featured_product integer



);








-- Primary Keys and Uniques








ALTER TABLE ONLY brand



ADD CONSTRAINT brand_pkey PRIMARY KEY (id);








ALTER TABLE ONLY brand



ADD CONSTRAINT brand_name UNIQUE (name);








ALTER TABLE ONLY favorite



ADD CONSTRAINT favorite_pkey PRIMARY KEY (id_user, id_product);








ALTER TABLE ONLY model



ADD CONSTRAINT model_pkey PRIMARY KEY (id);








ALTER TABLE ONLY model



ADD CONSTRAINT model_name UNIQUE (name);








ALTER TABLE ONLY "order"



ADD CONSTRAINT order_pkey PRIMARY KEY (id);








ALTER TABLE ONLY payment



ADD CONSTRAINT payment_pkey PRIMARY KEY (id);








ALTER TABLE ONLY product



ADD CONSTRAINT product_pkey PRIMARY KEY (id);








ALTER TABLE ONLY product



ADD CONSTRAINT product_name UNIQUE (name);








ALTER TABLE ONLY history_product



ADD CONSTRAINT history_product_pkey PRIMARY KEY (id);








ALTER TABLE ONLY product_category



ADD CONSTRAINT product_category_pkey PRIMARY KEY (id);








ALTER TABLE ONLY featured_product



ADD CONSTRAINT featured_product_pkey PRIMARY KEY (id);








ALTER TABLE ONLY product_order



ADD CONSTRAINT product_order_pkey PRIMARY KEY (id_product,id_order);








ALTER TABLE ONLY review



ADD CONSTRAINT review_pkey PRIMARY KEY (id);








ALTER TABLE ONLY single_category



ADD CONSTRAINT single_category_pkey PRIMARY KEY (id_product, id_product_category);








ALTER TABLE ONLY "user"



ADD CONSTRAINT user_pkey PRIMARY KEY (id);








ALTER TABLE ONLY "user"



ADD CONSTRAINT user_email_key UNIQUE (email);








ALTER TABLE ONLY single_featured_product



ADD CONSTRAINT single_featured_product_pkey PRIMARY KEY (id_product, id_featured_product);













-- Foreign Keys








ALTER TABLE ONLY favorite



ADD CONSTRAINT favorite_id_user_fkey FOREIGN KEY (id_user) REFERENCES "user"(id) ON UPDATE CASCADE;








ALTER TABLE ONLY favorite



ADD CONSTRAINT favorite_id_product_fkey FOREIGN KEY (id_product) REFERENCES product(id) ON UPDATE CASCADE;








ALTER TABLE ONLY model



ADD CONSTRAINT model_id_brand_fkey FOREIGN KEY (id_brand) REFERENCES brand(id) ON UPDATE CASCADE;








ALTER TABLE ONLY "order"



ADD CONSTRAINT order_id_user_fkey FOREIGN KEY (id_user) REFERENCES "user"(id) ON UPDATE CASCADE;








ALTER TABLE ONLY payment



ADD CONSTRAINT payment_id_order_fkey FOREIGN KEY (id_order) REFERENCES "order"(id) ON UPDATE CASCADE;








ALTER TABLE ONLY product



ADD CONSTRAINT product_id_model_fkey FOREIGN KEY (id_model) REFERENCES model(id) ON UPDATE CASCADE;








ALTER TABLE ONLY product_order



ADD CONSTRAINT product_order_id_product_fkey FOREIGN KEY (id_product) REFERENCES product(id) ON UPDATE CASCADE;








ALTER TABLE ONLY product_order



ADD CONSTRAINT product_order_id_order_fkey FOREIGN KEY (id_order) REFERENCES "order"(id) ON UPDATE CASCADE;








ALTER TABLE ONLY review



ADD CONSTRAINT review_id_user_fkey FOREIGN KEY (id_user) REFERENCES "user"(id) ON UPDATE CASCADE;








ALTER TABLE ONLY review



ADD CONSTRAINT review_id_product_fkey FOREIGN KEY (id_product) REFERENCES product(id) ON UPDATE CASCADE;








ALTER TABLE ONLY single_category



ADD CONSTRAINT single_category_id_product_fkey FOREIGN KEY (id_product) REFERENCES product(id) ON UPDATE CASCADE;








ALTER TABLE ONLY single_category



ADD CONSTRAINT single_category_id_product_category_fkey FOREIGN KEY (id_product_category) REFERENCES product_category(id) ON UPDATE CASCADE;








ALTER TABLE ONLY single_history_product



ADD CONSTRAINT single_history_product_id_history_product_fkey FOREIGN KEY (id_history_product) REFERENCES history_product(id) ON UPDATE CASCADE;








ALTER TABLE ONLY single_history_product



ADD CONSTRAINT single_history_product_id_product_fkey FOREIGN KEY (id_product) REFERENCES product(id) ON UPDATE CASCADE;








ALTER TABLE ONLY single_featured_product



ADD CONSTRAINT single_featured_product_id_product_fkey FOREIGN KEY (id_product) REFERENCES product(id) ON UPDATE CASCADE;








ALTER TABLE ONLY single_featured_product



ADD CONSTRAINT single_featured_product_id__featured_product_fkey FOREIGN KEY (id_featured_product) REFERENCES featured_product(id) ON UPDATE CASCADE;

```










GROUP1753, 12/03/2018
Daniel Pereira Machado - up201506365@fe.up.pt
David Rafael Silva Falcão - up201506571@fe.up.pt 
José Pedro Dias de Almeida Machado - up201504779@fe.up.pt
Sofia Catarina Bahamonde Alves - up201504570@fe.up.pt
