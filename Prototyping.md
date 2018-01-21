# Prototyping notes
This page is a scratch pad used for prototyping.

## Users REST service
Let's prototype a User REST endpoint written in Java, backend mySQL.

### MySQL
Tables
```sql

mysql> show create table RoleMappings;
+--------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Table        | Create Table                                                                                                                                                              |
+--------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| RoleMappings | CREATE TABLE `RoleMappings` (
  `UserName` varchar(20) NOT NULL,
  `Role` varchar(255) NOT NULL,
  PRIMARY KEY (`UserName`,`Role`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1 |
+--------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
1 row in set (0,00 sec)

mysql> show create table Tokens;
+--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Table  | Create Table                                                                                                                                                                                                                               |
+--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Tokens | CREATE TABLE `Tokens` (
  `Token` char(36) NOT NULL,
  `UserName` varchar(20) NOT NULL,
  `Expires` bigint(20) unsigned DEFAULT NULL,
  `Scopes` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`Token`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1 |
+--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
1 row in set (0,00 sec)

mysql> show create table Users
    -> ;
+-------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Table | Create Table                                                                                                                                                                                         |
+-------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Users | CREATE TABLE `Users` (
  `UserName` varchar(20) NOT NULL,
  `Email` varchar(255) DEFAULT NULL,
  `Password` varchar(255) NOT NULL,
  PRIMARY KEY (`UserName`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1 |
+-------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
1 row in set (0,00 sec)
```
Creating a table.
```sql
CREATE TABLE Users (
    UserName varchar(20) NOT NULL,
    Email varchar(255),
    Password varchar(255) NOT NULL,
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
### Java web service
A netbeans guide (RESTful Web Services from Database) was used to create a sample endpoint for managing humans.
A web.xml was created, like so
```xml
<?xml version="1.0" encoding="UTF-8"?>

<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
         version="3.1">
    <session-config>
        <session-timeout>
            30
        </session-timeout>
    </session-config>
    <servlet>
        <servlet-name>Jersey REST Service</servlet-name>
        <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
        <!-- Register resources and providers under com.vogella.jersey.first package. -->
        <init-param>
            <param-name>jersey.config.server.provider.packages</param-name>
            <param-value>se.stolpjakten.api.service.service</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>Jersey REST Service</servlet-name>
        <url-pattern>/api/*</url-pattern>
    </servlet-mapping>    
</web-app>
```
And some tests were performed to see that it worked, eg.
**GET** one human
```http
GET http://localhost:8080/stolpjaktenAPI/api/humans/admin HTTP/1.1
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)
```
```http
HTTP/1.1 200 OK
Server: GlassFish Server Open Source Edition  4.1.1
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  4.1.1  Java/Oracle Corporation/1.8)
Content-Type: application/xml
Date: Sat, 30 Dec 2017 22:11:10 GMT
Content-Length: 174

<?xml version="1.0" encoding="UTF-8" standalone="yes"?><humans><email>admin@stoljakten.se</email><password>FFZ739</password><salt>10</salt><userName>admin</userName></humans>
```
**POST**
```http
POST http://localhost:8080/stolpjaktenAPI/api/humans/ HTTP/1.1
Content-Type: application/xml
Content-Length: 138
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)

<humans>
   <email>admin2@stoljakten.se</email>
   <password>FFZ740</password>
   <salt>10</salt>
   <userName>admin2</userName>
</humans>
```
```http
HTTP/1.1 204 No Content
Server: GlassFish Server Open Source Edition  4.1.1
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  4.1.1  Java/Oracle Corporation/1.8)
Date: Sat, 30 Dec 2017 22:31:49 GMT
```
**PUT**
```http
PUT http://localhost:8080/stolpjaktenAPI/api/humans/admin4 HTTP/1.1
Content-Type: application/xml
Content-Length: 138
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)

<humans>
   <email>admin4@stoljakten.se</email>
   <password>FFZ838</password>
   <salt>10</salt>
   <userName>admin4</userName>
</humans>
```
```http
HTTP/1.1 204 No Content
Server: GlassFish Server Open Source Edition  4.1.1
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  4.1.1  Java/Oracle Corporation/1.8)
Date: Sat, 30 Dec 2017 22:33:06 GMT
```
**DELETE**
```http
DELETE http://localhost:8080/stolpjaktenAPI/api/humans/admin4 HTTP/1.1
Content-Type: application/json
Content-Length: 0
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)
```
```http
HTTP/1.1 204 No Content
Server: GlassFish Server Open Source Edition  4.1.1
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  4.1.1  Java/Oracle Corporation/1.8)
Date: Sat, 30 Dec 2017 22:33:54 GMT
```
**GET** All humans
```http
GET http://localhost:8080/stolpjaktenAPI/api/humans/ HTTP/1.1
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)
```
```http
HTTP/1.1 200 OK
Server: GlassFish Server Open Source Edition  4.1.1
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  4.1.1  Java/Oracle Corporation/1.8)
Content-Type: application/xml
Date: Sat, 30 Dec 2017 22:34:48 GMT
Content-Length: 314

<?xml version="1.0" encoding="UTF-8" standalone="yes"?><humanss><humans><email>admin@stoljakten.se</email><password>FFZ739</password><salt>10</salt><userName>admin</userName></humans><humans><email>admin2@stoljakten.se</email><password>FFZ740</password><salt>10</salt><userName>admin2</userName></humans></humanss>
```
**Note!** The above requests do not follow the REST interface guidelines, but are just here to document the progress of the prototyping work.

## Oauth 
Prototyping Oauth. 
We are not using using _authorization code grant_ flow but instead _Resource Owner Password Credentials Grant_ flow and grant the API client all user rights for the API (StolpjaktenAPI). This means there is no real need *at this time* to use scopes - but it could be something to deal with in the future. For example, the user could create a token to be used by another user to do troubleshooting on the user account. A token with limited scope would be useful in that case. This token could for instance exclude the scope needed for social API calls (ie sending and receiving messages from others).

However, since API in the long term is intended to be used by both regular users and administrators, and possibly other defined roles - the tokens will implicitly (through user) carry role information.

### MySQL
```sql
CREATE TABLE Tokens (
    Token char(36) NOT NULL,
    UserName varchar(20) NOT NULL,
    Expires bigint unsigned,
    Password varchar(255),
    Scopes varchar(255),
    PRIMARY KEY (Token)
);
```

```sql
CREATE TABLE RoleMappings (
    UserName varchar(20) NOT NULL,
    Role varchar(255) NOT NULL,
    PRIMARY KEY (UserName,Role)
);
```



