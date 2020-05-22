Now supporting
- URL located config store
- MySQL database store

# Setting up MySQL
```sql
CREATE DATABASE configuration;
CREATE TABLE config_items (
    ID int NOT NULL AUTO_INCREMENT,
    name varchar(255) NOT NULL,
    value varchar(255) ,
    last_updated DATETIME NOT NULL,
    PRIMARY KEY (ID)
);
```
 