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

### selects
1. select [column names,] from table 
1. to select all columns from table you can use the asterisk (*)
1. select * from administrative.country;
1. to specify columns you would use: select iso_a3, geom from administrative.country;

### select + where
1. to search for specific entries and values -- for example: select all columns of table country where column "admin" is equal to France
1. select * from administrative.country where "admin" = 'France';

