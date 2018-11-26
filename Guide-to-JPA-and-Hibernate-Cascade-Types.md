JPA allows you to propagate the state transition from a parent entity to a child. For this purpose, the JPA javax.persistence.CascadeType defines various cascade types:

* ALL - cascades all entity state transitions

* PERSIST - cascades the entity persist operation.

* MERGE - cascades the entity merge operation.

* REMOVE - cascades the entity remove operation.

* REFRESH - cascades the entity refresh operation.

* DETACH - cascades the entity detach operation.

Additionally, the CascadeType.ALL will propagate any Hibernate-specific operation, which is defined by the org.hibernate.annotations.CascadeType enum:

* SAVE_UPDATE - cascades the entity saveOrUpdate operation.

* REPLICATE - cascades the entity replicate operation.

* LOCK - cascades the entity lock operation.

Cascading only makes sense only for Parent-Child associations (the Parent entity state transition being cascaded to its Child entities). Cascading from Child to Parent is not very useful and usually, it’s a mapping code smell.

The following examples will explain some of the aforementioned cascade operations using the following entities:
```java
@Entity
public class Person {

    @Id
    private Long id;

    private String name;

    @OneToMany(mappedBy = "owner", cascade = CascadeType.ALL)
    private List < Phone > phones = new ArrayList < > ();

    //Getters and setters are omitted for brevity

    public void addPhone(Phone phone) {
        this.phones.add(phone);
        phone.setOwner(this);
    }
}


@Entity
public class Phone {

    @Id
    private Long id;

    @Column(name = "`number`")
    private String number;

    @ManyToOne(fetch = FetchType.LAZY)
    private Person owner;

    //Getters and setters are omitted for brevity
}
```
## CascadeType.PERSIST
The CascadeType.PERSIST allows us to persist a child entity along with the parent one.
### CascadeType.PERSIST example
```java
Person person = new Person();
person.setId( 1L );
person.setName( "John Doe" );

Phone phone = new Phone();
phone.setId( 1L );
phone.setNumber( "123-456-7890" );

person.addPhone( phone );

entityManager.persist( person );
```
The above hibernate code prints following SQL statements at the console:
```java
INSERT INTO Person ( name, id )
VALUES ( 'John Doe', 1 )

INSERT INTO Phone ( `number`, person_id, id )
VALUE ( '123-456-7890', 1, 1 )
```
From above SQL statements proves that when Person persist into a database it also persists it's child Phone object.
## CascadeType.MERGE
The CascadeType.MERGE allows us to merge a child entity along with the parent one.

### CascadeType.MERGE example
```java
Phone phone = entityManager.find( Phone.class, 1L );
Person person = phone.getOwner();

person.setName( "John Doe Jr." );
phone.setNumber( "987-654-3210" );

entityManager.clear();

entityManager.merge( person );
```
The above hibernate code prints following SQL statements at the console:
```sql
SELECT
    p.id as id1_0_1_,
    p.name as name2_0_1_,
    ph.owner_id as owner_id3_1_3_,
    ph.id as id1_1_3_,
    ph.id as id1_1_0_,
    ph."number" as number2_1_0_,
    ph.owner_id as owner_id3_1_0_
FROM
    Person p
LEFT OUTER JOIN
    Phone ph
        on p.id=ph.owner_id
WHERE
    p.id = 1
```
During a merge, the current state of the entity is copied onto the entity version that was just fetched from the database. That’s the reason why Hibernate executed the SELECT statement which fetched both the Person entity along with its children.

## CascadeType.REMOVE
The CascadeType.REMOVE allows us to remove a child entity along with the parent one. Traditionally, Hibernate called this operation delete, that’s why the org.hibernate.annotations.CascadeType provides a DELETE cascade option. However, CascadeType.REMOVE and org.hibernate.annotations.CascadeType.DELETE are identical.

### CascadeType.REMOVE example
```java
Person person = entityManager.find( Person.class, 1L );

entityManager.remove( person );
```
The above hibernate code prints following SQL statements at the console:
```sql
DELETE FROM Phone WHERE id = 1

DELETE FROM Person WHERE id = 1
```
## CascadeType.DETACH
CascadeType.DETACH is used to propagate the detach operation from a parent entity to a child.

### CascadeType.DETACH example
```java
Person person = entityManager.find( Person.class, 1L );
assertEquals( 1, person.getPhones().size() );
Phone phone = person.getPhones().get( 0 );

assertTrue( entityManager.contains( person ));
assertTrue( entityManager.contains( phone ));

entityManager.detach( person );

assertFalse( entityManager.contains( person ));
assertFalse( entityManager.contains( phone ));
```
## CascadeType.LOCK
Although unintuitively, CascadeType.LOCK does not propagate a lock request from a parent entity to its children. Such a use case requires the use of the PessimisticLockScope.EXTENDED value of the javax.persistence.lock.scope property.

However, CascadeType.LOCK allows us to reattach a parent entity along with its children to the currently running Persistence Context.

### CascadeType.LOCK example
```java
Person person = entityManager.find( Person.class, 1L );
assertEquals( 1, person.getPhones().size() );
Phone phone = person.getPhones().get( 0 );

assertTrue( entityManager.contains( person ) );
assertTrue( entityManager.contains( phone ) );

entityManager.detach( person );

assertFalse( entityManager.contains( person ) );
assertFalse( entityManager.contains( phone ) );

entityManager.unwrap( Session.class )
		.buildLockRequest( new LockOptions( LockMode.NONE ) )
		.lock( person );

assertTrue( entityManager.contains( person ) );
assertTrue( entityManager.contains( phone ) );
```

## CascadeType.REFRESH
The CascadeType.REFRESH is used to propagate the refresh operation from a parent entity to a child. The refresh operation will discard the current entity state, and it will override it using the one loaded from the database.

### CascadeType.REFRESH example
```java
Person person = entityManager.find( Person.class, 1L );
Phone phone = person.getPhones().get( 0 );

person.setName( "John Doe Jr." );
phone.setNumber( "987-654-3210" );

entityManager.refresh( person );

assertEquals( "John Doe", person.getName() );
assertEquals( "123-456-7890", phone.getNumber() );
```
The above hibernate code prints following SQL statements at the console:
```sql
SELECT
    p.id as id1_0_1_,
    p.name as name2_0_1_,
    ph.owner_id as owner_id3_1_3_,
    ph.id as id1_1_3_,
    ph.id as id1_1_0_,
    ph."number" as number2_1_0_,
    ph.owner_id as owner_id3_1_0_
FROM
    Person p
LEFT OUTER JOIN
    Phone ph
        ON p.id=ph.owner_id
WHERE
    p.id = 1
```
In the aforementioned example, you can see that both the Person and Phone entities are refreshed even if we only called this operation on the parent entity only.

## CascadeType.REPLICATE
The CascadeType.REPLICATE is to replicate both the parent and the child entities. The replicate operation allows you to synchronize entities coming from different sources of data.

### CascadeType.REPLICATE example
```java
Person person = new Person();
person.setId( 1L );
person.setName( "John Doe Sr." );

Phone phone = new Phone();
phone.setId( 1L );
phone.setNumber( "(01) 123-456-7890" );
person.addPhone( phone );

entityManager.unwrap( Session.class ).replicate( person, ReplicationMode.OVERWRITE );
```
The above hibernate code prints following SQL statements at the console:
```sql
SELECT
    id
FROM
    Person
WHERE
    id = 1

SELECT
    id
FROM
    Phone
WHERE
    id = 1

UPDATE
    Person
SET
    name = 'John Doe Sr.'
WHERE
    id = 1

UPDATE
    Phone
SET
    "number" = '(01) 123-456-7890',
    owner_id = 1
WHERE
    id = 1
```
As illustrated by the SQL statements being generated, both the Person and Phone entities are replicated to the underlying database rows.

## JPA vs Hibernate Cascade Types
Hibernate supports all JPA Cascade Types and some additional legacy cascading styles. The following table draws an association between JPA Cascade Types and their Hibernate native API equivalent:

<table>
<tbody><tr>
<th><em>JPA EntityManager</em> action</th>
<th><em>JPA CascadeType</em></th>
<th><em>Hibernate</em> native <em>Session</em> action</th>
<th><em>Hibernate</em> native <em>CascadeType</em></th>
<th><em>Event Listener</em></th>
</tr>
<tr>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html#detach%28java.lang.Object%29">detach(entity)</a></td>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/CascadeType.html#DETACH">DETACH</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/Session.html#evict%28java.lang.Object%29">evict(entity)</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#DETACH">DETACH</a> or <a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#EVICT"><del>EVICT</del></a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/event/internal/DefaultEvictEventListener.html">Default Evict Event Listener</a></td>
</tr>
<tr>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html#merge%28T%29">merge(entity)</a></td>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/CascadeType.html#MERGE">MERGE</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/Session.html#merge%28java.lang.Object%29">merge(entity)</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#MERGE">MERGE</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/event/internal/DefaultMergeEventListener.html">Default Merge Event Listener</a></td>
</tr>
<tr>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html#persist%28java.lang.Object%29">persist(entity)</a></td>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/CascadeType.html#PERSIST">PERSIST</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/Session.html#persist%28java.lang.Object%29">persist(entity)</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#PERSIST">PERSIST</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/event/internal/DefaultPersistEventListener.html">Default Persist Event Listener</a></td>
</tr>
<tr>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html#refresh%28java.lang.Object%29">refresh(entity)</a></td>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/CascadeType.html#REFRESH">REFRESH</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/Session.html#refresh%28java.lang.Object%29">refresh(entity)</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#REFRESH">REFRESH</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/event/internal/DefaultRefreshEventListener.html">Default Refresh Event Listener</a></td>
</tr>
<tr>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html#remove%28java.lang.Object%29">remove(entity)</a></td>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/CascadeType.html#REMOVE">REMOVE</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/Session.html#delete%28java.lang.Object%29">delete(entity)</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#REMOVE">REMOVE</a> or <a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#DELETE">DELETE</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/event/internal/DefaultDeleteEventListener.html">Default Delete Event Listener</a></td>
</tr>
<tr>
<td></td>
<td></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/Session.html#saveOrUpdate%28java.lang.Object%29">saveOrUpdate(entity)</a><p></p>
</td><td><a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#SAVE_UPDATE">SAVE_UPDATE</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/event/internal/DefaultSaveOrUpdateEventListener.html">Default Save Or Update Event Listener</a></td>
</tr>
<tr>
<td></td>
<td></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/Session.html#replicate%28java.lang.Object,%20org.hibernate.ReplicationMode%29">replicate(entity, replicationMode)</a><p></p>
</td><td><a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#REPLICATE">REPLICATE</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/event/internal/DefaultReplicateEventListener.html">Default Replicate Event Listener</a></td>
</tr>
<tr>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html#lock%28java.lang.Object,%20javax.persistence.LockModeType%29">lock(entity, lockModeType)</a></td>
<td></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/Session.html#buildLockRequest%28org.hibernate.LockOptions%29">buildLockRequest(entity, lockOptions)</a><p></p>
</td><td><a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#LOCK">LOCK</a></td>
<td><a href="https://docs.jboss.org/hibernate/orm/4.3/javadocs/org/hibernate/event/internal/DefaultLockEventListener.html">Default Lock Event Listener</a></td>
</tr>
<tr>
<td>All the above EntityManager methods</td>
<td><a href="http://docs.oracle.com/javaee/7/api/javax/persistence/CascadeType.html#ALL">ALL</a></td>
<td>All the above Hibernate Session methods</td>
<td><a href="https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/annotations/CascadeType.html#ALL">ALL</a></td>
<td></td>
</tr>
</tbody></table>

From this table we can conclude that:

* There’s no difference between calling persist, merge or refresh on the JPA EntityManager or the Hibernate Session.
* The JPA remove and detach calls are delegated to Hibernate delete and evict native operations.
* Only Hibernate supports replicate and saveOrUpdate. While replicate is useful for some very specific scenarios (when the exact entity state needs to be mirrored between two distinct DataSources), the persist and merge combo is always a better alternative than the native saveOrUpdate operation.

As a rule of thumb, you should always use persist for TRANSIENT entities and merge for DETACHED ones.

The saveOrUpdate shortcomings (when passing a detached entity snapshot to a Session already managing this entity) had lead to the merge operation predecessor: the now extinct saveOrUpdateCopy operation.

* The JPA lock method shares the same behaviour with Hibernate lock request method.
* The JPA CascadeType.ALL doesn’t only apply to EntityManager state change operations, but to all Hibernate CascadeTypes as well. So if you mapped your associations with CascadeType.ALL, you can still cascade Hibernate specific events. For example, you can cascade the JPA lock operation (although it behaves as reattaching, instead of an actual lock request propagation), even if JPA doesn’t define a CascadeType.LOCK.