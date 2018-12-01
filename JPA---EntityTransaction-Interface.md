EntityTransaction Interface used to control transactions on resource-local entity managers. The EntityManager.getTransaction() method returns the EntityTransaction interface.

EntityTransaction is a class which is used to manage the operations for an EntityManager instance. There is one-to-one relationship exists between EntityTransaction and EntityManager.
EntityTransaction Interface provides important methods to handle Transactions in JPA based applications. The below are important methods of EntityTransaction Interface:
## EntityTransaction Interface - Method Summary 

### EntityTransaction Interface - Class Diagram
The below class diagram shows a list of methods that EntityTransaction Interface provides.

diagram here

* void	begin() - Start a resource transaction.
* void	commit() - Commit the current resource transaction, writing any unflushed changes to the database.
* boolean	getRollbackOnly() - Determine whether the current resource transaction has been marked for rollback.
* boolean	isActive() - Indicate whether a resource transaction is in progress.
* void	rollback() - Roll back the current resource transaction.
* void	setRollbackOnly() - Mark the current resource transaction so that the only possible outcome of the transaction is for the transaction to be rolled back.

## EntityTransaction Interface Example
Let's use few important EntityTransaction interface methods to handle transactions in JPA based applications.


