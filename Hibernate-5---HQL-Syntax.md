HQL syntax is defined as an ANTLR grammar. The grammar files are included in the grammar directory of the Hibernate core download. (ANTLR is a tool for building language parsers). Lets outline the syntax for the four fundamental CRUD operations here:


## HQL Update Statement
UPDATE alters the details of existing objects in the database. In-memory entities, managed or not, will not be updated to reflect changes resulting from issuing UPDATE statements. Here’s the syntax of the UPDATE statement:

HQL update statement syntax:
```sql
UPDATE [VERSIONED]
   [FROM] path [[AS] alias] [, ...]
   SET property = value [, ...]
   [WHERE logicalExpression]
```
* path – a fully qualified name of the entity or entities
* alias – used to abbreviate references to specific entities or their properties, and must be used when property names in the query would otherwise be ambiguous.
* VERSIONED – means that the update will update time stamps, if any, that are part of the entity being updated.
* property – names of properties of entities listed in the FROM path.
* logicalExpression – a where clause.

An example of the update in action might look like this. In this example, we are updating student data with a HQL update query.

hql update statement example:
```java
// save the student object
String hql = "UPDATE Student set firstName = :firstName " + "WHERE id = :studentId";
Query query = session.createQuery(hql);
query.setParameter("firstName", student.getFirstName());
query.setParameter("studentId", 1);
int result = query.executeUpdate();
System.out.println("Rows affected: " + result);
```
## HQL Delete Statement
DELETE removes the details of existing objects from the database. In-memory entities will not be updated to reflect changes resulting from DELETE statements. This also means that Hibernate’s cascade rules will not be followed for deletions carried out using HQL. However, if you have specified cascading deletes at the database level (either directly or through Hibernate, using the @OnDelete annotation), the database will still remove the child rows.

Here’s the syntax of the DELETE statement:

HQL delete statement syntax
```sql
DELETE
   [FROM] path [[AS] alias]
   [WHERE logicalExpression]
```
In practice, deletes might look like this:

hql delete statement example:
```java
String hql = "DELETE FROM Student " + "WHERE id = :studentId";
Query query = session.createQuery(hql);
query.setParameter("studentId", id);
int result = query.executeUpdate();
System.out.println("Rows affected: " + result);
```
## HQL Insert Statement
An HQL INSERT cannot be used to directly insert arbitrary entities—it can only be used to insert entities constructed from information obtained from SELECT queries (unlike ordinary SQL, in which an INSERT command can be used to insert arbitrary data into a table, as well as insert values selected from other tables).

Here’s the syntax of the INSERT statement:

```sql
INSERT INTO EntityName
	properties_list
SELECT properties_list
FROM ...
```
The properties list are the names of properties of entities listed in the FROM path of the incorporated SELECT query. The select query is an HQL SELECT query (as described in the next section).

As this HQL statement can only use data provided by an HQL select, its application can be limited. An example of copying users to a purged table before actually purging them might look like this:

HQL insert statement example:
```java
String hql = "INSERT INTO Student (firstName, lastName, email) " +
"SELECT firstName, lastName, email FROM Student";
Query query = session.createQuery(hql);
int result = query.executeUpdate();
System.out.println("Rows affected: " + result);
```
## HQL Select Statement
An HQL SELECT is used to query the database for classes and their properties. Here’s the syntax of the SELECT statement:

HQL select statement example:
```sql
[SELECT [DISTINCT] property [, ...]]
   FROM path [[AS] alias] [, ...] [FETCH ALL PROPERTIES]
   WHERE logicalExpression
   GROUP BY property [, ...]
   HAVING logicalExpression
   ORDER BY property [ASC | DESC] [, ...]
```
The fully qualified name of an entity is a path. The alias names may be used to abbreviate references to specific entities or their properties and must be used when property names used in the query would otherwise be ambiguous.

The property names are the names of properties of entities listed in the FROM path.

If FETCH ALL PROPERTIES is used, then lazy loading semantics will be ignored, and all the immediate properties of the retrieved object(s) will be actively loaded (this does not apply recursively).

WHERE is used to create HQL select query with where clause.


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