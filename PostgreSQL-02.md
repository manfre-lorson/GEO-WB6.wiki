## add data to PostgreSQL

### add table to Postgres
1. add geo_wb6_test (table from yesterday) to Qgis
1. load table to postgres


![grafik](https://github.com/user-attachments/assets/7f57d1d0-6f37-45c2-a882-3b04a9a6f636)

### enter your first select statement
1. in DBeaver
1. go to SQL Script
1. execute: 

```sql
select * from geo_wb6_test;
```
1. check entries for countrycode


### add schema to database geo_wb6
1. open DBeaver
1. open new (or use your existing) SQL script
1. execute: create schema administrative;

![image](https://github.com/user-attachments/assets/f1022849-fb69-4c90-9a6b-03395e87f854)



### download country file 
1. https://github.com/manfre-lorson/GEO-WB6/blob/main/PostgreSQL-data/countries.gpkg

1. open file in QGIS
1. open DB Manager -- Database -- DB Manager

![image](https://github.com/user-attachments/assets/06fbfef2-ab31-443a-974f-6193df2cedbc)

1. add file to schema "administrative"
1. use table name: country

``` sql
select * from administrative.country limit 4;
```







