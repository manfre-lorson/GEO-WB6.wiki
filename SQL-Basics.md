## SQL
SQL -- Structured Query Language

## overview 

``` sql
Create -- user, database, schema, table, view, index, extension
Alter —- change properties of user, database, table
Insert —- insert data into table
Update —- update existing entries 
Select —- query the data inside a database
Drop —- delete user, database, table, view
```

## basic vocabulary
```
- alter    - insert
- select   - where
- order    - limit
- set      - join
- on       - update
- create   - group by
```


## Structure 

![grafik](https://github.com/user-attachments/assets/d30f70dd-5e53-4cce-b549-c50f67f1627d)<br>
([searchsqlserver.techtarget.com](http://searchsqlserver.techtarget.com/feature/How-to-use-the-SELECT-statement-in-SQL))


### Selects
```sql
-- view table of countries
select * from administrative.country;

-- view table with a subset of 3 columns and with countries starting with H
select "admin", iso_a3, geom from administrative.country where "admin" like 'H%';
```

### difference between double quotes " and single quotes '
#### double quotes "
refers to column names, if column names are written with a upper letters or are similar to sql specific names / functions like: min, max, count


``` sql
-- select all 
select admin from administrative.country;
-- see result

-- rename column
alter table administrative.country rename column admin to "CountryName" ;

--
select CountryName from adiminstrative.country; -- this will fail

select "CountryName" from administrative.country;
```

#### single quotes
refers to values

``` sql
select * from administrative.country where "CountryName" = The Bahamas; -- this will fail
select * from administrative.country where "CountryName" = 'The Bahamas';

```
## SQL Operators

#### Comparison Operators
```
= 	Equal to 	
> 	Greater than 	
< 	Less than 	
>= 	Greater than or equal to 	
<= 	Less than or equal to 	
<> 	Not equal to
```


#### Logical Operators
```
AND 	TRUE if all the conditions separated by AND is TRUE 	
IN 	TRUE if the operand is equal to one of a list of expressions 	
LIKE 	TRUE if the operand matches a pattern 	
iLIKE 	TRUE if the operand matches a pattern - case insensitive
NOT 	Displays a record if the condition(s) is NOT TRUE 	
OR 	TRUE if any of the conditions separated by OR is TRUE 	
```

#### wildcards
```
_    One letter
%    Unknown number of letters
```

For using like / ilike, you need wildcards

To select all countries starting with E

``` SQL
Select * from administrative.country where “admin” like ‘E%’;

—- search for countries having a w in name
Select * from administrative.county where “admin” ilike ‘%w%’;

—- search for country codes ending with ‘er’
Select * from administrative.country where iso_a3 ilike ‘_er’;

—- combine wildcards
Select * from administrative.country where “admin” ilike ‘_b%’;
```

#### query your data with different operators

``` SQL

Select “admin”, geom from administrative.country where iso_a3 ilike ‘_s_’ or iso_a3 ilike ‘f%’;
```

## JOINS

![grafik](https://github.com/user-attachments/assets/814ef63b-8e3d-4a64-86aa-e11dd03e10a5)



```sql
select gb.*, ac."CountryName", ac.geom as countrygeom from gbif as gb 
left join administrative.country as ac on gb.countrycode = ac.iso_a2 
where ac."CountryName" =  'Albania';
```


## CREATE TABLE and INSERT data
 ```sql
create table people ("fid" serial, "name" varchar(25), firstname varchar(25), 
countrycode3 varchar(3), city varchar(20));

Insert into people ("name", firstname, countrycode3, city) values ('Mustermann', 'Max', 'GER', 'Musterstadt');
```

Add an additional entry

``` SQL
Select * from people;
```


## alter table and update 

``` sql
Alter table people add column inhabitants integer;

Select * from people;

Update people set inhabitants = 123456; —- updates all rows

—- updat just on line
Update people set inhabitants = 654321 where “name” = ‘Mustermann’;

—- better to use primary key for update
```



