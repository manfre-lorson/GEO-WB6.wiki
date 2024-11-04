## create database via cmd / terminal
1. open cmd / terminal
1. navigate to c:/programs/qgis../bin
1. (createuser geo_wb6)
1. createdb geo_wb6

![cmd / terminal](https://github.com/manfre-lorson/GEO-WB6/blob/main/wikidata/day_01/01_cmd_terminal.png)

## create database via DBeaver
1. open DBeaver
1. open new SQL script
1. enter: create database geo_wb6; --and execute


## open dbeaver and add new connection
![create connection](https://github.com/manfre-lorson/GEO-WB6/blob/main/wikidata/day_01/02_create_connection.png)

Insert 
- Host: localhost
- Database: geo_wb6
- User: postgres 
- password: add some password

![connection settings](https://github.com/manfre-lorson/GEO-WB6/blob/main/wikidata/day_01/03_connection_settings.png)

## add postgis to database
1. open new SQL script
1. execute: create extension postgis;

## add database connection to QGIS
![image](https://github.com/user-attachments/assets/d0167931-5cfe-41cd-8643-e1688bc516e3)



**fill data for connection**



![image](https://github.com/user-attachments/assets/1b7628e0-f49f-4b63-aa13-089ec9ab7b87)


