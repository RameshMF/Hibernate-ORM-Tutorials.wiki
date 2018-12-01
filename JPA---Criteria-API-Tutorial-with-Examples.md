The JPA Criteria API provides an alternative way for defining JPA queries, which is mainly useful for building dynamic queries whose exact structure is only known at runtime.

Criteria API defines a platform-independent criteria queries, written in Java programming language. It was introduced in JPA 2.0. The main purpose behind this is to provide a type-safe way to express a query.

## Steps to create Criteria Query
To create a Criteria query, follow the below steps: -
### Step 1. Creating an entity manager factory object
The EntityManagerFactory interface present in java.persistence package is used to provide an entity manager.
```java
EntityManagerFactory entityManagerFactory = Persistence.createEntityManagerFactory("PERSISTENCE");
```
* Persistence - The Persistence is a bootstrap class which is used to obtain an EntityManagerFactory interface.
* createEntityManagerFactory() method - The role of this method is to create and return an EntityManagerFactory for the named persistence unit. Thus, this method contains the name of the persistence unit passed in the Persistence.xml file.
### Step 2: Obtaining an entity manager from a factory
```java
EntityManager entityManager = entityManagerFactory.createEntityManager();
```
* EntityManager - An EntityManager is an interface
* createEntityManager() method - It creates new application-managed EntityManager
### Step 3: Create criteriaBuilder instance
Create an object of CriteriaBuilder interface by invoking getCriteriaBuilder() method on the instance of EntityManager interface.
```java
CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();
```
### Step 4: Create an instance of CriteriaQuery interface to create a query object
```java
CriteriaQuery<Student> criteriaQuery = criteriaBuilder.createQuery(Student.class);
```
### Step 5: Call from method on CriteriaQuery object to set the query root
```java
Root<Student> root = criteriaQuery.from(Student.class);
```
### Step 6: Specify the item that is to be returned in the query result
```java
CriteriaQuery<Student> select = criteriaQuery.select(root);
```
### Step 7: Get query result
```java
List<Student> students = entityManager.createQuery(select).getResultList();
```
## JPA Criteria API Queries
The JPA Criteria API provides an alternative way for defining JPA queries, which is mainly useful for building dynamic queries whose exact structure is only known at runtime.

CriteriaQuery interface provides below methods to work with Criteria API

* CriteriaQuery<T>	distinct(boolean distinct) - Specify whether duplicate query results will be eliminated.
* List<Order>	getOrderList() - Return the ordering expressions in order of precedence.
* Set<ParameterExpression<?>>	getParameters() - Return the parameters of the query.
* CriteriaQuery<T>	groupBy(Expression<?>... grouping) - Specify the expressions that are used to form groups over the query results.
* CriteriaQuery<T>	groupBy(List<Expression<?>> grouping) - Specify the expressions that are used to form groups over the query results.
* CriteriaQuery<T>	having(Expression<Boolean> restriction) - Specify a restriction over the groups of the query.
* CriteriaQuery<T>	having(Predicate... restrictions) - Specify restrictions over the groups of the query according the conjunction of the specified restriction predicates.
* CriteriaQuery<T>	multiselect(List<Selection<?>> selectionList) - Specify the selection items that are to be returned in the query result.
* CriteriaQuery<T>	multiselect(Selection<?>... selections) - Specify the selection items that are to be returned in the query result.
* CriteriaQuery<T>	orderBy(List<Order> o) - Specify the ordering expressions that are used to order the query results.
* CriteriaQuery<T>	orderBy(Order... o) - Specify the ordering expressions that are used to order the query results.
* CriteriaQuery<T>	select(Selection<? extends T> selection) - Specify the item that is to be returned in the query result.
* CriteriaQuery<T>	where(Expression<Boolean> restriction) - Modify the query to restrict the query result according to the specified boolean expression.
* CriteriaQuery<T>	where(Predicate... restrictions) - Modify the query to restrict the query result according to the conjunction of the specified restriction predicates.

Let's use above important methods to demonstrates the usage of Criteria APIs.

### 1. JPA Criteria SELECT Clause
The SELECT clause is used to fetch the data from a database. The data can be retrieved in the form of single expression or multiple expressions. In Criteria API, each form is expressed differently.

Let's create a JPA entity - Student.java
```java
package net.javaguides.hibernate.entity;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name = "student")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")
    private int id;

    @Column(name = "first_name")
    private String firstName;

    @Column(name = "last_name")
    private String lastName;

    @Column(name = "email")
    private String email;

    public Student() {

    }

    public Student(String firstName, String lastName, String email) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.email = email;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    @Override
    public String toString() {
        return "Student [id=" + id + ", firstName=" + firstName + ", lastName=" + lastName + ", email=" + email + "]";
    }
}
```
Let's select all columns from Student table. Below code display all columns from student table.
```java
private static void findEntities() {
    EntityManager entityManager = JPAUtil.getEntityManagerFactory().createEntityManager();

    // create criteriaBuilder instance
    CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();

    // create criteriaQuery instance using criteriaBuilder
    CriteriaQuery < Student > criteriaQuery = criteriaBuilder.createQuery(Student.class);

    // Call from a method on a CriteriaQuery object to set the query root.
    Root < Student > root = criteriaQuery.from(Student.class);

    // Specify the item that is to be returned in the query result.
    CriteriaQuery < Student > select = criteriaQuery.select(root);

    List < Student > students = entityManager.createQuery(select).getResultList();
    students.forEach(s - > System.out.println(s.getFirstName() + " " + s.getLastName()));
}
```

### Few More SELECT clause examples
#### Single Selection

Setting a single expression SELECT clause is straightforward.

For example, the following JPQL query:
```sql
SELECT DISTINCT c.currency FROM Country c
```
can be built as a criteria query as follows:
```java
  CriteriaQuery<Country> q = cb.createQuery(Country.class);
  Root<Country> c = q.from(Country.class);
  q.select(c.get("currency")).distinct(true);
```
#### Multi Selection

The following JPQL query:
```sql
SELECT c.name, c.capital.name FROM Country c
```
can be defined using the criteria API as follows:
```java
  CriteriaQuery<Object[]> q = cb.createQuery(Object[].class);
  Root<Country> c = q.from(Country.class);
  q.select(cb.array(c.get("name"), c.get("capital").get("name")));
```
The array method builds a CompoundSelection instance, which represents results as arrays.

The following code demonstrates execution of the query and iteration over the results:
```java
  List<Object[]> results = em.createQuery(q).getResultList();
  for (Object[] result : results) {
      System.out.println("Country: " + result[0] + ", Capital: " + result[1]);
  }
```
#### CriteriaBuilder's tuple

The Tuple interface can be used as a clean alternative to Object[]:
```java
  CriteriaQuery<Tuple> q = cb.createTupleQuery();
  Root<Country> c = q.from(Country.class);
  q.select(cb.tuple(c.get("name"), c.get("capital").get("name")));
```
The tuple method builds a CompoundSelection instance, which represents Tuple results.

The following code demonstrates execution of the query and iteration over the results:
```java
  List<Tuple> results = em.createQuery(q).getResultList();
  for (Tuple t : results) {
      System.out.println("Country: " + t.get(0)  + ", Capital: " + t.get(1));
  }
```
The Tuple interface defines several other methods for accessing the result data.
#### CriteriaQuery's multiselect
The CriteriaQuery interface provides a shortcut method - multiselect, which takes a variable number of arguments representing multiple selections, and builds a CompoundSelection instance based on the expected query results.

For example, the following invocation of multiselect:
```java
  q.multiselect(c.get("name"), c.get("capital").get("name"));
```
is equivalent to using select with one of the factory methods (array, tuple or construct) as demonstrated above.

### FROM and JOIN in Criteria Queries
#### Criteria Query Roots
The CriteriaQuery's from method serves as a factory of Root instances.

For example, the following JPQL query, which defines two uncorrelated range variables - c1, c2:
```sql
SELECT c1, c2 FROM Country c1, Country c2
```
can be built as a criteria query using the following code:
```java
  CriteriaQuery<Country> q = cb.createQuery(Country.class);
  Root<Country> c1 = q.from(Country.class);
  Root<Country> c2 = q.from(Country.class);
  q.multiselect(c1, c2);
```
Unlike other CriteriaQuery methods - invocation of the from method does not override a previous invocation of that method. Every time the from method is invoked - a new variable is added to the query.

#### Criteria Query Joins
JOIN variables are represented in criteria queries by the Join interface (and its sub interfaces).

For example, the following JPQL query:
```sql
SELECT c, p.name FROM Country c LEFT OUTER JOIN c.capital p
```
can be built as a criteria query using the following code:
```java
  CriteriaQuery<Country> q = cb.createQuery(Country.class);
  Root<Country> c = q.from(Country.class);
  Join<Country> p = c.join("capital", JoinType.LEFT);
  q.multiselect(c, p.get("name"));
```
The From interface provides various forms of the join method. Every invocation of join adds a new JOIN variable to the query. Since From is the super interface of both Root and Join - join methods can be invoked on Root instances (as demonstrated above) as well as on previously built Join instances.

### Criteria Query Fetch Joins
The following JPQL query:
```sql
SELECT c FROM Country c JOIN FETCH c.capital
```
can be built as a criteria query using the following code:
```java
  CriteriaQuery<Country> q = cb.createQuery(Country.class);
  Root<Country> c = q.from(Country.class);
  Fetch<Country,Capital> p = c.fetch("capital");
  q.select(c);
```
Several forms of the fetch method are defined in the Path interface, which represents path expressions and is also the super interface of the Root and Join interfaces.

### JPA ORDER BY Clause
The ORDER BY clause is used to sort the data and arrange them either in ascending or descending order. The CriteriaQuery interface provides orderBy() method to define the type of ordering.

Let's consider below sql which orders students by thier firstName.
```sql
select student0_.id as id1_0_, student0_.email as email2_0_, student0_.first_name as first_na3_0_, student0_.last_name as last_nam4_0_ from student student0_ order by student0_.first_name asc
```
can be defined using the criteria API as follows:
```java
private static void orderBy() {
    EntityManager entityManager = JPAUtil.getEntityManagerFactory().createEntityManager();

    entityManager.getTransaction().begin();

    // create criteriaBuilder instance
    CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();

    // create criteriaQuery instance using criteriaBuilder
    CriteriaQuery < Student > criteriaQuery = criteriaBuilder.createQuery(Student.class);

    // Call from method on CriteriaQuery object to set the query root.
    Root < Student > root = criteriaQuery.from(Student.class);

    // using orderBy clause and asc type
    criteriaQuery.orderBy(criteriaBuilder.asc(root.get("firstName")));

    // Now, call the select method of CriteriaQuery Object to specify type of query
    // result.
    CriteriaQuery < Student > select = criteriaQuery.select(root);

    // Create an instance of Query interface and specify the type of method used to
    // access the database records
    TypedQuery < Student > typedQuery = entityManager.createQuery(select);

    // Execute a SELECT query and return the query results as a typed List.
    List < Student > students = typedQuery.getResultList();

    students.forEach(s - > System.out.println(s.getFirstName() + " " + s.getLastName()));

    entityManager.getTransaction().commit();

    entityManager.close();
}
```
### GROUP BY and HAVING in Criteria Queries
The CriteriaQuery interface provides methods for setting the GROUP BY and HAVING clauses.

For example, the following JPQL query:
```sql
SELECT c.currency, SUM(c.population)
FROM Country c
WHERE 'Europe' MEMBER OF c.continents
GROUP BY c.currency
HAVING COUNT(c) > 1
```
can be built using the criteria query API as follows:
```java
CriteriaQuery<Country> q = cb.createQuery(Country.class);
  Root<Country> c = q.from(Country.class);
  q.multiselect(c.get("currency"), cb.sum(c.get("population")));
  q.where(cb.isMember("Europe", c.get("continents")));
  q.groupBy(c.get("currency"));
  g.having(cb.gt(cb.count(c), 1));
```
The CriteriaBuilder interface provides methods for building aggregate expressions:

* count, countDistinct - return a long type expression representing the number of elements.
* sum , sumAsLong, sumAsDouble - return an expression representing the sum of values.
* avg - returns a double type expression representing the average of numeric values.
* min, least - return an expression representing the minimum of comparable values.
* max, greatest - return an expression representing the maximum of comparable values.
The groupBy method takes a variable number of arguments specifying one or more grouping expressions (or a list of expressions in another form of groupBy).

### JPA Criteria WHERE Clause
The WHERE clause is used to apply conditions on database and fetch the data on the basis of that condition. In Criteria API, the where() method of AbstractQuery interface is used to set conditions.

In this example, we are adding where clause condition like:

```java
private static void where() {
    EntityManager entityManager = JPAUtil.getEntityManagerFactory().createEntityManager();

    entityManager.getTransaction().begin();

    // create criteriaBuilder instance
    CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();

    // create criteriaQuery instance using criteriaBuilder
    CriteriaQuery < Student > criteriaQuery = criteriaBuilder.createQuery(Student.class);

    // Call from method on CriteriaQuery object to set the query root.
    Root < Student > root = criteriaQuery.from(Student.class);

    // using where clause
    criteriaQuery.where(criteriaBuilder.equal(root.get("firstName"), "Ramesh"));

    List < Student > students = entityManager.createQuery(criteriaQuery).getResultList();

    students.forEach(s - > System.out.println(s.getFirstName() + " " + s.getLastName()));

    entityManager.getTransaction().commit();

    entityManager.close();
}
```
The above code produces below sql:
```sql
select student0_.id as id1_0_, student0_.email as email2_0_, student0_.first_name as first_na3_0_, student0_.last_name as last_nam4_0_ from student student0_ where student0_.first_name=?
```
### Few More Criteria WHERE Clause Examples
#### Single Restriction
The first where method takes one Expression<Boolean> argument and uses it as the WHERE clause content (overriding previously set WHERE content if any).

For example, the following JPQL query:
```sql
SELECT c FROM Country c WHERE c.population > :p
```
can be built by using the criteria query API as follows:
```java
  CriteriaQuery<Country> q = cb.createQuery(Country.class);
  Root<Country> c = q.from(Country.class);
  q.select(c);
  ParameterExpression<Integer> p = cb.parameter(Integer.class);
  q.where(cb.gt(c.get("population"), p));
```
#### Multiple Restrictions
The second where method takes a variable number of arguments of Predicate type and uses an AND conjunction as the WHERE clause content (overriding previously set WHERE content if any):

For example, the following JPQL query:
```sql
SELECT c FROM Country WHERE c.population > :p AND c.area < :a
```
can be built as a criteria query as follows:
```java
  CriteriaQuery q = cb.createQuery(Country.class);
  Root<Country> c = q.from(Country.class);
  q.select(c);
  ParameterExpression<Integer> p = cb.parameter(Integer.class);
  ParameterExpression<Integer> a = cb.parameter(Integer.class);
  q.where(
      cb.gt(c.get("population"), p),
      cb.lt(c.get("area"), a)
  );
```
The where setting above is equivalent to explicitly building an AND conjunction, as so:
```java
  q.where(
      cb.and(
          cb.gt(c.get("population"), p),
          cb.lt(c.get("area"), a)
      )
  );
```
The variable argument form of the where method always uses AND. Therefore, using OR requires building an OR expression explicitly:
```java
  q.where(
      cb.or(
          cb.gt(c.get("population"), p),
          cb.lt(c.get("area"), a)
      )
  );
```
