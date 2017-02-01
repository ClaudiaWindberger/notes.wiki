SQL is a programming language designed to manipulate and manage data stored in relational databases. A relational database is a database that organizes information into one or more tables.

#BASICS
##CREATE A TABLE
Commands in SQL are named clauses and always spelled in capitals (below CREATE TABLE)
Parameters are lists of columns, values, data types etc (below columns)

```sql
CREATE TABLE table_name (
    column_1 data_type, 
    column_2 data_type, 
    column_3 data_type
  );
```
Example:
```sql
CREATE TABLE celebs (id INTEGER, name TEXT, age INTEGER);
```

##ADD ROW TO A TABLE
```sql
INSERT INTO celebs (id, name, age) 
VALUES (1, 'Justin Bieber', 21);
```
You need to identify the columns first

##VIEW CONTENT OF A TABLE
Select all
```sql
SELECT * 
FROM celebs;
```
Select specific column
```sql
SELECT name 
FROM celebs;
```

##EDIT ROWS
```sql
UPDATE celebs 
SET age = 22 
WHERE id = 1; 
```
Will update column age where column with name "id" = 1

#ADD COLUMN TO A TABLE
```sql
ALTER TABLE celebs ADD COLUMN twitter TEXT; 
```
Again it will need the data type (like when creating table)

#DELETE ROWS
where value in column twitter is NULL
```sql
DELETE FROM celebs 
WHERE twitter IS NULL;
```

#QUERIES
##Select more columns from a table
```sql
SELECT name, imdb_rating 
FROM movies;
```
##Select a column but only return unique values
```sql
SELECT DISTINCT genre 
FROM movies;
```
##Filter (WHERE)
```sql
SELECT * 
FROM movies 
WHERE imdb_rating > 8;
```
###Compare similar values
```sql
SELECT * 
FROM movies
WHERE name LIKE 'Se_en';
```
The _ means you can substitute any individual character here without breaking the pattern.
```sql
SELECT * 
FROM movies
WHERE name LIKE '%man%';
```
% is a wildcard character that matches zero or more missing letters in the pattern.

###BETWEEN
```sql
SELECT * 
FROM movies
WHERE name BETWEEN 'A' AND 'J';
```
```sql
SELECT * 
FROM movies
WHERE year BETWEEN 1990 AND 2000;
```

###Multiple filters
AND
```sql
SELECT *
FROM movies
WHERE year BETWEEN 1990 AND 2000
AND genre = "comedy";
```
OR
```sql
SELECT * 
FROM movies
WHERE genre = 'comedy'
OR year < 1980;
```

##Order
```sql
SELECT * 
FROM movies
ORDER BY imdb_rating DESC;
```

##Limit
Only returns lowest 3 rows
```sql
SELECT * 
FROM movies
ORDER BY imdb_rating ASC
LIMIT 3;
```

#AGGREGATE FUNCTIONS (calculations)
##Count
The number of rows
```sql
SELECT COUNT(*) FROM apps;
```
With a filter
```sql
SELECT COUNT(*)
FROM apps
WHERE price = 0;
```

##Group by
Take each unique value from a column and count amount of rows
```sql
SELECT price, COUNT(*) FROM apps
GROUP BY price;
```
This will list each price and count how many apps have this price

###In combination with filter
```sql
SELECT price, COUNT(*) 
FROM apps
WHERE downloads > 20000
GROUP BY price;
```

##SUM
```sql
SELECT SUM(downloads) 
FROM apps;
```
In combination with group
```sql
SELECT category, SUM(downloads)
FROM apps
GROUP BY category;
```

##MAX/MIN
Shows the most popular one
```sql
SELECT MAX(downloads)
FROM fake_apps;
```
In compination with group
```sql
SELECT name, category, MAX(downloads) 
FROM apps
GROUP BY category;
```
Shows most popular of each category

##Average
```sql
SELECT AVG(downloads) 
FROM apps;
```
Combine with group and round to 2 decimals
```sql
SELECT price, ROUND(AVG(downloads), 2) 
FROM apps
GROUP BY price;
```

#MULTIPLE TABLES
Define primary key on which tables can be combared
```sql
CREATE TABLE artists(id INTEGER PRIMARY KEY, name TEXT)
```
By specifying that the id column is the PRIMARY KEY, SQL makes sure that:
None of the values in this column are NULL
Each value in this column is unique

Database
Those two will return the same, the album table contains a column with the artist id
```sql
SELECT * FROM albums WHERE artist_id = 3;
SELECT * FROM artists WHERE id = 3;
```

##Get data from different tables
```sql
SELECT *
FROM albums
JOIN artists ON
  albums.artist_id = artists.id;
```
Select all albums and join them with artists -> to do so look at artist_id in albums and compare to id in artists

##If one table has missing values in the column you use to compare
For example not all albums include the artist but you still want them to be included
```sql
SELECT *
FROM albums
LEFT JOIN artists ON
  albums.artist_id = artists.id;
```
This makes sure all values in the left table appear - even if there is no matching value in the right table - NULL values will appear
(left table means first table in statement)

##Renaming column names for the result
It can be confusing if two tables have the same column heading, so we just rename it:
```sql
SELECT
  albums.name AS 'Album',
  albums.year,
  artists.name AS 'Artist'
FROM
  albums
JOIN artists ON
  albums.artist_id = artists.id
WHERE
  albums.year > 1980;
```

#SUBQUERIES
Also called table transformation. We nest one query with another.

##Non correlating subqueries
A non-correlated subquery is a subquery that can be run independently of the outer query.
Example: We did a query to find out which airports have an elevation level of more than 2000 
```sql
SELECT code 
  FROM airports 
  WHERE elevation > 2000;
```
We want to use this as a filter for another query:
```sql
SELECT * 
FROM flights 
WHERE origin in (
    SELECT code 
    FROM airports 
    WHERE elevation > 2000);
```

Can also be performed on a single table
Example: We'd like to know how many flights there are on average on Fridays
```sql
SELECT a.dep_month, a.dep_day_of_week, AVG(a.flight_count) AS average_flights
  FROM (
        SELECT dep_month, dep_day_of_week,ndep_date,
               COUNT(*) AS flight_count
        FROM flights
        GROUP BY 1,2,3
       ) a
 GROUP BY 1,2
 ORDER BY 1,2;
```
The inner query provides the count of flights by day, and the outer query uses the inner query’s result set to compute the average by day of week of a given month.

##Correlating subqueries
A row is processed in the outer query.Then, for that particular row in the outer query, the subquery is executed.

In this example, we will find the list of all flights whose distance is above average for their carrier.
```sql
SELECT id
FROM flights AS f
WHERE distance > (
  SELECT AVG(distance)
  FROM flights
  WHERE carrier = f.carrier);
```

#UNIONS
Allow us to use data from different tables - query a merged result

If you need to merge rows you can simply use JOIN (see above). If you want to merge columns you need to use UNION.
```sql
SELECT brand FROM legacy_products
UNION 
SELECT brand FROM new_products;
```
The number and order of columns must be the same

##Allow duplicate values
```sql
SELECT id, sale_price FROM order_items
UNION ALL
SELECT id, sale_price FROM order_items_historic;
```
The result can be included in other queries
```sql
SELECT count(*) FROM (
  SELECT id, sale_price FROM order_items
  UNION ALL
  SELECT id, sale_price FROM order_items_historic) as a;
```

##Intersect
Returns all rows from first table if it finds it in second table.
For example we want to find out what brands of new products are already in store
```sql
SELECT brand FROM new_products
INTERSECT
SELECT brand FROM legacy_products;
```

##Except
Is the other way around - returns rows from the first SELECT that aren't in the second SELECT
```sql
SELECT category FROM new_products
EXCEPT
SELECT category FROM legacy_products;
```

#AGGREGATE FUNCTIONS
Date collected from multiple rows
An example is count function

##NULL
!NOTE it's IS NOT NULL or IS NULL (not != NULL)

##Case statements
```sql
SELECT
    CASE
        WHEN elevation < 500 THEN 'Low'
        WHEN elevation BETWEEN 500 AND 1999 THEN 'Medium'
        WHEN elevation >= 2000 THEN 'High'
        ELSE 'Unknown'
    END AS elevation_tier
    , COUNT(*)
FROM airports
GROUP BY 1;
```
If ELSE is not included, the result will be NULL. Also notice the shorthand method of referencing columns to use in GROUP BY, so we don't have to rewrite the entire Case Statement.

elevation_tier is the output column

###CASE WHEN
Only display result when case is true
```sql
SELECT    state, 
    COUNT(CASE WHEN elevation >= 2000 THEN 1 ELSE NULL END) as count_high_elevation_aiports 
FROM airports 
GROUP BY state;
```

Combined with SUM example:
We want to sum the total flight distance and compare that to the sum of flight distance from a particular airline
```sql
SELECT origin, sum(distance) as total_flight_distance, sum(CASE WHEN carrier = 'UA' THEN distance ELSE 0 END) as total_united_flight_distance 
FROM flights 
GROUP BY origin;
```

Combined with mathematical operators:
We want to find out the percent of flight distance that is from United by origin airport.
```sql
SELECT origin, 100.0*(sum(CASE WHEN carrier = 'UN' THEN distance ELSE 0 END)/sum(distance)) as percentage_flight_distance_from_united 
FROM flights 
GROUP BY origin;
```

#Date, Time and String Functions
1. Date: YYYY-MM-DD
2. Datetime or Timestamp: YYYY-MM-DD hh:mm:ss

```sql
SELECT DATETIME(delivery_time);
FROM baked_goods;
```

We'd like to know the number of baked_goods manufactured by day
```sql
SELECT DATE(manufacture_time), count(*) as count_baked_goods
FROM baked_goods
GROUP BY DATE(manufacture_time);
```
The same is possible with TIME

##Increment date or time
Each dessert in our baked_goods table is inspected 2 hours, 30 minutes, and 1 day after the manufacture time
```sql
SELECT DATETIME(manufacture_time, '+2 hours', '30 minutes', '1 day') as inspection_time
FROM baked_goods;
```

##Round numbers
```sql
SELECT ROUND(ingredients_cost, 4) as rounded_cost
FROM baked_goods;
```
Rounds to 4 decimals

##SUM numbers
```sql
SELECT (number1 + number2);
```

##MAX / MIN
Finds the overall greatest number
```sql
SELECT id, MAX(ingredients_cost, packaging_cost)
FROM baked_goods;
```

##String manipulation

###Combine strings
```sql
SELECT first_name || ' ' || last_name as full_name
FROM bakeries;
```

###Replace
Replace all underscores with spaces
```sql
SELECT id, REPLACE(ingredients,'_',' ') as item_ingredients
from baked_goods;
```
