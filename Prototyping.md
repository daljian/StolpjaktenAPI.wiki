# Prototyping notes
This page is a scratch pad used for prototyping.

## Users REST service
Let's prototype a User REST endpoint written in Java, backend mySQL.

### MySQL
```sql
CREATE TABLE Humans (
    UserName varchar(20) NOT NULL,
    Email varchar(255),
    Password varchar(255),
    Salt int,
    PRIMARY KEY (UserName)
);
```