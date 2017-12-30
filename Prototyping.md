# Prototyping notes
This page is a scratch pad used for prototyping.

## Users REST service
Let's prototype a User REST endpoint written in Java, backend mySQL.

### MySQL
Creating a table.
```sql
CREATE TABLE Humans (
    UserName varchar(20) NOT NULL,
    Email varchar(255),
    Password varchar(255),
    Salt int,
    PRIMARY KEY (UserName)
);
```
Enter dummy data (not using hashed password + salt at this point)
```sql
insert into Humans set UserName="admin", Email="admin@stoljakten.se", Password="FFZ739", Salt=10;

select * from Humans;
+----------+---------------------+----------+------+
| UserName | Email               | Password | Salt |
+----------+---------------------+----------+------+
| admin    | admin@stoljakten.se | FFZ739   |   10 |
+----------+---------------------+----------+------+
1 row in set (0,00 sec)

```