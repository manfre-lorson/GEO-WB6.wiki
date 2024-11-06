## SQL
SQL -- Structured Query Language

## needed vocabulary
- alter
- insert
- select
- where
- order
- limit
- set
- join
- on
- update
- create


## Structure 

![grafik](https://github.com/user-attachments/assets/d30f70dd-5e53-4cce-b549-c50f67f1627d)<br>
([searchsqlserver.techtarget.com](http://searchsqlserver.techtarget.com/feature/How-to-use-the-SELECT-statement-in-SQL))


### selects
```sql
-- view table of countries
select * from administrative.country;

-- view table with a subset of 3 columns and with countries starting with H
select "admin", iso_a3, geom from administrative.country where "admin" like 'H%';
```


### select + where
1. to search for specific entries and values -- for example: select all columns of table country where column "admin" is equal to France
1. select * from administrative.country where "admin" = 'France';

