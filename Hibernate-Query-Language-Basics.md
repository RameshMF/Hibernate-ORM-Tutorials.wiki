Hibernate Query Language (HQL) is an object-oriented query language, similar to SQL, but instead of operating on tables and columns, HQL works with persistent objects and their properties. HQL queries are translated by Hibernate into conventional SQL queries, which in turns perform an action on a database.

Although you can use SQL statements directly with Hibernate using Native SQL, I would recommend using HQL whenever possible to avoid database portability hassles and to take advantage of Hibernate's SQL generation and caching strategies.

Keywords like SELECT, FROM, and WHERE, etc., are not case sensitive, but properties like table and column names are case sensitive in HQL.

## FROM Clause
You will use FROM clause if you want to load complete persistent objects into memory. Following is the simple syntax of using FROM clause −
```java
String hql = "FROM Student";
Query query = session.createQuery(hql);
List results = query.list();
```
If you need to fully qualify a class name in HQL, just specify the package and class name as follows −
```java
String hql = "FROM net.javaguides.hibernate.entity.Student";
Query query = session.createQuery(hql);
List results = query.list();
```
## AS Clause
The AS clause can be used to assign aliases to the classes in your HQL queries, especially when you have long queries. For instance, our previous simple example would be the following −
```java
String hql = "FROM Student AS S";
Query query = session.createQuery(hql);
List results = query.list();
```
The AS keyword is optional and you can also specify the alias directly after the class name, as follows −
```java
String hql = "FROM Student S";
Query query = session.createQuery(hql);
List results = query.list();
```
## SELECT Clause
The SELECT clause provides more control over the result set then the from clause. If you want to obtain few properties of objects instead of the complete object, use the SELECT clause. Following is the simple syntax of using the SELECT clause to get a just first_name field of the Student object −
```java
String hql = "SELECT S.firstName FROM Student S";
Query query = session.createQuery(hql);
List results = query.list();
```
It is notable here that S.firstName is a property of a Student object rather than a field of the EMPLOYEE table.

## WHERE Clause
If you want to narrow the specific objects that are returned from storage, you use the WHERE clause. Following is the simple syntax of using WHERE clause −
```java
String hql = "FROM Student S WHERE S.id = 10";
Query query = session.createQuery(hql);
List results = query.list();
```
## ORDER BY Clause
To sort your HQL query's results, you will need to use the ORDER BY clause. You can order the results by any property on the objects in the result set either ascending (ASC) or descending (DESC). Following is the simple syntax of using ORDER BY clause −
```java
String hql = "FROM Student S WHERE S.id > 10 ORDER BY S.email DESC";
Query query = session.createQuery(hql);
List results = query.list();
```
If you wanted to sort by more than one property, you would just add the additional properties to the end of the order by clause, separated by commas as follows −
```java
String hql = "FROM Student S WHERE S.id > 10 " +
             "ORDER BY S.firstName DESC, S.lastName DESC ";
Query query = session.createQuery(hql);
List results = query.list();
```
## GROUP BY Clause
This clause lets Hibernate pull information from the database and group is based on the value of an attribute and, typically, use the result to include an aggregate value. Following is the simple syntax of using GROUP BY clause −

```java
String hql = "SELECT SUM(S.is), E.firtName FROM Student S " +
             "GROUP BY S.college";
Query query = session.createQuery(hql);
List results = query.list();
```
## Using Named Parameters
Hibernate supports named parameters in its HQL queries. This makes writing HQL queries that accept input from the user easy and you do not have to defend against SQL injection attacks. Following is the simple syntax of using named parameters −
```java
String hql = "FROM Student S WHERE S.id = :student_id";
Query query = session.createQuery(hql);
query.setParameter("student_id",10);
List results = query.list();
```
## UPDATE Clause
Bulk updates are new to HQL with Hibernate 3 and delete work differently in Hibernate 3 than they did in Hibernate 2. The Query interface now contains a method called executeUpdate() for executing HQL UPDATE or DELETE statements.

The UPDATE clause can be used to update one or more properties of one or more objects. Following is the simple syntax of using UPDATE clause −
```java
String hql = "UPDATE Student set firstName= :firstName "  + 
             "WHERE id = :student_id";
Query query = session.createQuery(hql);
query.setParameter("firstName", 1000);
query.setParameter("student_id", 10);
int result = query.executeUpdate();
System.out.println("Rows affected: " + result);
```
## DELETE Clause
The DELETE clause can be used to delete one or more objects. Following is the simple syntax of using DELETE clause −
```java
String hql = "DELETE FROM Student "  + 
             "WHERE id = :student_id";
Query query = session.createQuery(hql);
query.setParameter("student_id", 10);
int result = query.executeUpdate();
System.out.println("Rows affected: " + result);
```
## INSERT Clause
HQL supports INSERT INTO clause only where records can be inserted from one object to another object. Following is the simple syntax of using INSERT INTO clause −
```
String hql = "INSERT INTO Student(firstName, lastName, email)"  + 
             "SELECT firstName, lastName, email FROM old_student";
Query query = session.createQuery(hql);
int result = query.executeUpdate();
System.out.println("Rows affected: " + result);
```
## Aggregate Methods
HQL supports a range of aggregate methods, similar to SQL. They work the same way in HQL as in SQL and following is the list of the available functions −

1. avg(property name) - The average of a property's value
2. count(property name or *) - The number of times a property occurs in the results
3. max(property name) - The maximum value of the property values
4. min(property name) - The minimum value of the property values
5. sum(property name) - The sum total of the property values

The distinct keyword only counts the unique values in the row set. The following query will return only unique count −
```java
String hql = "SELECT count(distinct E.firstName) FROM Student S";
Query query = session.createQuery(hql);
List results = query.list();
```
## Pagination using Query
There are two methods of the Query interface for pagination.

1. Query setFirstResult(int startPosition) - This method takes an integer that represents the first row in your result set, starting with row 0.
2. Query setMaxResults(int maxResult) - This method tells Hibernate to retrieve a fixed number maxResults of objects.

Using the above two methods together, we can construct a paging component in our web or Swing application. Following is the example, which you can extend to fetch 10 rows at a time −
```java
String hql = "FROM Student";
Query query = session.createQuery(hql);
query.setFirstResult(1);
query.setMaxResults(10);
List results = query.list();
```