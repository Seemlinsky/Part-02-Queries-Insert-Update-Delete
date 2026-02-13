## INSERT    

### Intro  
Let's say we want to insert a new *category* called *Test* into the database. We can do that like this:  
  
```sql  
INSERT INTO category(id, name)  
VALUES(999, 'Test1');  
```  
  
The `(id, name)` part list the names of the column we want to provide data for, while the `(999, 'Test')` contains the actual data in the same order. So how did we come up with *999*? We actually just guessed that this was a free id - if it turned out to be taken, our `INSERT` query would fail. Bad idea. There's a better way:  
  
```sql  
INSERT INTO category(name)  
VALUES('Test2');  
```  
  
Here, we leave the `id` column unspecified. That is allowed, because the `id` column has a default value defined. (We'll learn about defining columns with default values later.) The default value for `id`, as is common for `id`s, is an auto-incrementing number. So in effect, each insert for which `id` is not specified, will assign a new unique `id` value.  
  
If we want to know which `id` value MySQL just generated for the last `INSERT` query in our session, we can use the following query:  
  
```sql  
SELECT LAST_INSERT_ID();  
```

We can insert multiple rows in a single query like this:  
  
```sql  
INSERT INTO category(name)  
VALUES ('Test3'), ('Test4');  
```

### 1.1  
Insert a new category called *Millennium* into the database, letting MySQL autogenerate the `id` for it. In a second query (separated by a semicolon `;`), show the name of the category with the highest `id`.  
  
```sql
INSERT INTO category(name)
VALUES ('Millennium');
```  
  
```sql
SELECT name
FROM category
ORDER BY id DESC
    LIMIT 1;
```  
  
Expected query count: 2  
Expected modified row count: 1  
Expected results:  
| **name**       |     | 
| ---------- | --- |
| Millennium |     |


### 1.2  
Insert a new actor called *Matthew McConaughey* into the database. In a second query, show the full row for all actors with last name *McConaughey*.  
  
```sql
INSERT INTO actor(first_name, last_name)
VALUES ('Matthew', 'McConaughey');
```  
  
```sql
SELECT *
FROM actor
WHERE last_name = 'McConaughey';
```  
  
Expected row count: 1  
Expected column names: id, first_name, last_name  
Expected query count: 3  
Expected modified row count: 1  
  
  
### 1.3  
Insert a new film into the database with name *Interstellar*, release year 2014, length 169, rating *PG-13*, rental duration 3, rental rate 4.99, replacement value 20.99. The description should be as follows: `A team of explorers travel through a wormhole in space in an attempt to ensure humanity's survival.`  
  
In a second query, show the full row for the film with the highest `id`.  
  
```sql
INSERT INTO film(title, description, release_year, rental_duration, rental_rate, length, replacement_cost, rating)
VALUES (
           'Interstellar',
           'A team of explorers travel through a wormhole in space in an attempt to ensure humanity''s survival.',
           2014,
           3,
           4.99,
           169,
           20.99,
           'PG-13'
       );
```  
  
```sql
SELECT *
FROM film
ORDER BY id DESC
    LIMIT 1;
```  
  
Expected query count: 2  
Expected modified row count: 1  
Expected results:  
| **id** | **title** | **description** | **release_year** | **rental_duration** | **rental_rate** | **length** | **replacement_cost** | **rating** |  
| --- | --- | --- | --- | --- | --- | --- | --- | --- |  
| 1001 | Interstellar | A team of explorers travel through a wormhole in space in an attempt to ensure humanity's survival. | 2014 | 3 | 4.99 | 169 | 20.99 | PG-13 |  
  
  
### 1.4  
Insert *Matthew McConaughey* as an actor for the film *Interstellar*. Remember that you cannot use literal `id` value in your queries, so you will need to use `INSERT INTO ... SELECT` or a number of subqueries.  
  
```sql
INSERT INTO film_actor(film_id, actor_id)
SELECT
        (SELECT id FROM film WHERE title = 'Interstellar' ORDER BY id DESC LIMIT 1),
    (SELECT id FROM actor WHERE first_name = 'Matthew' AND last_name = 'McConaughey' ORDER BY id DESC LIMIT 1);
```  

Expected query count: 1 
Expected modified row count: 1  


### 1.5  
Add the film *Interstellar* to the inventory of the *Sakila Super Store Lethbridge*. Again: there should be no literal `ids` in your query!  
  
```sql
INSERT INTO inventory(film_id, store_id)
SELECT
        (SELECT id FROM film WHERE title = 'Interstellar' ORDER BY id DESC LIMIT 1),
    (SELECT id FROM store WHERE name = 'Sakila Super Store Lethbridge');
```  
  
Expected modified row count: 1  
Expected tables: film inventory store  
  
  
### 1.6  
Insert a new staff member named *Bob Alisson*, working at the store at *28 PostgreSQL Boulevard*, into the database. You can make up the rest of his personal information.  
  
```sql
INSERT INTO staff(first_name, last_name, email, store_id, active, address, city, country, district)
VALUES (
           'Bob',
           'Alisson',
           'bob@temp.com',
           (SELECT id FROM store WHERE address = '28 PostgreSQL Boulevard'),
           1,
           '1 Main Street',
           'Roosendaal',
           'Netherlands',
           'Noord-Brabant'
       );
```  
  
Expected modified row count: 1  

  
## UPDATE  

### 2.1   
Update staff member *Bob Alisson*'s email address to `bob@vhs-forever.com`. Write a second query that shows the email addresses and the store id for all staff members.  

```sql
UPDATE staff
SET email = 'bob@vhs-forever.com'
WHERE first_name = 'Bob'
  AND last_name = 'Alisson';
```  
  
```sql
SELECT email, store_id
FROM staff;
```  
  
Expected unordered results:  
| email | store_id |  
| --- | --- |  
| Mike.Hillyer@sakilastaff.com | 1 |  
| Jon.Stephens@sakilastaff.com | 2 |  
| Han.Solo@sakilastaff.com | 1 |  
| bob@vhs-forever.com | 2 |  
  
  
### 2.2  
Use a single query to move all films with id 970 and higher to the store with id 2. Write a second query that shows the id and the number of items in the inventory for all stores.  

```sql
UPDATE inventory
SET store_id = 2
WHERE film_id >= 970;
```  
  
```sql
SELECT s.id, COUNT(i.id) AS items
FROM store s
         LEFT JOIN inventory i
                   ON i.store_id = s.id
GROUP BY s.id
ORDER BY s.id;
```  
  
Expected query count: 2  
Expected modified row count: 149  
Expected unordered results:  
| **store_id** | **count** |  
| --- | --- |  
| 1 | 2187 |  
| 2 | 2395 |  
  
  
### 2.3  
Update all customers with first or last name *Morris* so that they are a customer of the store with id 1.  
  
```sql
UPDATE customer
SET store_id = 1
WHERE first_name = 'Morris'
   OR last_name = 'Morris';
```  

Expected modified row count: 2  
  
  
### 2.4  
Update all payments conducted on the 14th of February 2007, so that everyone has a 50 cent discount. *Hint:* the `time` column contains a full timestamp, including the date. Use the `DATE` function to extract just the date from it.  

```sql
UPDATE payment
SET amount = amount - 0.50
WHERE DATE(time) = '2007-02-14';
```  
  
Expected modified row count: 12  


## DELETE   

### 3.1  
Remove the *New* category ( id 13 ) association from all the films that have it. Note that you should *not* remove the film or the category, only the link between the two. You *are* allowed to just use a literal id for the category this time.  
  
```sql
DELETE FROM film_category
WHERE category_id = 13;
```  
  
Expected modified row count: 184  
  
  
### 3.2  
Remove the category with the name *New*.  
  
```sql
DELETE FROM category
WHERE name = 'New';
```  
  
Expected modified row count: 1  
  
  
### 3.3  
  
Delete all rentals that have been rented out on 30th of May on 2005.  

```sql
DELETE FROM rental
WHERE DATE(rental_time) = '2005-05-30';
```  
  
Expected modified row count: 155  


## Subqueries   

### Intro
Please use the following formatting for subqueries:  

```sql  
SELECT s.first_name, s.last_name  
FROM staff s
WHERE s.id IN (  
        SELECT r.staff_id
        FROM rental r 
        WHERE r.rental_time > '2005-05-26'
)  
```  

In addition to the previous rules:  
* You should put the sub query on a new line and indented for clarity.  
* The opening bracket `(` should be located on the line before the new line and the closing bracket `)` should be placed on a new line, aligning with the start of the line with the matching opening bracket.

### 4.1  
Show the first and last names for all customers that have the same first name as any of the staff members. Use the `IN` keyword and a subquery for this. Do *not* use `JOIN`.  
 
```sql
SELECT first_name, last_name
FROM customer
WHERE first_name IN (
    SELECT first_name
    FROM staff
)
ORDER BY first_name, last_name;
```  
  
Expected row count: 2 
Expected tables: customer staff  
Expected  results:  
| **first_name** | **last_name** |  
| --- | --- |  
| Mike | Way |  
| Jon | Wiles |  
  
  
### 4.2  
For all inventory items for films that have the word *bug* ( case insensitive ) in their titles, set the store id to 2.  
   
```sql
UPDATE inventory
SET store_id = 2
WHERE film_id IN (
    SELECT id
    FROM film
    WHERE LOWER(title) LIKE '%bug%'
);
```  
  
Expected modified row count: 9  
  
  
### 4.3  
Show the average length of all films with a length longer than the overall average film length.  
   
```sql
SELECT AVG(length) AS avg
FROM film
WHERE length > (
    SELECT AVG(length)
    FROM film
    );
```  
  
Expected tables: film film  
Expected results:  
| **avg**      |     | 
| -------- | --- |
| 150.9163 |     |
  
  
### 4.4  
Show the titles of all films that have been released in the same year as the latest 'G' rated film where 'Sean Guiness' was an actor in, ordered by film title.  
  
```sql
SELECT title
FROM film
WHERE release_year = (
    SELECT MAX(f.release_year)
    FROM film f
    WHERE f.rating = 'G'
      AND f.id IN (
        SELECT film_id
        FROM film_actor
        WHERE actor_id = (
            SELECT id
            FROM actor
            WHERE first_name = 'Sean'
              AND last_name = 'Guiness'
        )
    )
)
ORDER BY title;
```  
  
Expected row count: 22  
Expected first results:  
| **title**              |     | 
| ------------------ | --- |
| Affair Prejudice   |     |
| Bill Others        |     |
| Chaplin License    |     |
| Clockwork Paradise |     |
| Darn Forrester     |     |
| Effect Gladiator   |     |
  
  
### 4.5  
Find the film buffs ( the binge watchers ). Display the customer ID and the number of rentals for each customer that has rented more films than the average. Sort the results by the descending number of rentals.

```sql
SELECT
    customer_id,
    COUNT(*) AS rentals
FROM rental
GROUP BY customer_id
HAVING COUNT(*) > (
    SELECT AVG(rental_count)
    FROM (
             SELECT COUNT(*) AS rental_count
             FROM rental
             GROUP BY customer_id
         ) t
)
ORDER BY rentals DESC;
```  
  
Expected row count: 286  
Expected tables: customer rental rental  
Expected first results:  
| **customer_id** | **rental_count** |  
| --- | --- | --- |  
| 148 | 46 |  
| 526 | 45 |  
| 144 | 42 |  
| 236 | 42 |  
| 75 | 41 |  
| 468 | 39 |  
| 178 | 39 |  
| 469 | 39 |  
| 197 | 38 |  
| 295 | 38 |  
  
  
### 4.6  
Relabel the millennium movies. Add the category *Millennium* (in film_category) to all the films that have no category yet and have a release year greater than 1999. Do *not* use `JOIN`. You *are* allowed to just use a literal id for the category this time.  
  
Next, write a second query that show the title of all films in the *Millennium* category.  

```sql
INSERT INTO film_category(film_id, category_id)
SELECT
    id,
    (SELECT id FROM category WHERE name = 'Millennium' ORDER BY id DESC LIMIT 1)
FROM film
WHERE release_year > 1999
  AND id NOT IN (
    SELECT film_id
    FROM film_category
    );
```  
  
```sql
SELECT title
FROM film
WHERE id IN (
    SELECT film_id
    FROM film_category
    WHERE category_id = (
        SELECT id
        FROM category
        WHERE name = 'Millennium'
        ORDER BY id DESC
    LIMIT 1
    )
    );
```  
  
Expected query count: 2  
Expected modified row count: 4  
Expected unordered results:  
| **title**        |     |
| ---------------- | --- |
| Effect Gladiator |     |
| Vanished Garden  |     |
| West Lion        |     |
| Interstellar     |     |
