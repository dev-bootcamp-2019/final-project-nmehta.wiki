The following design patterns were incorporated into this project:

### Restricting Access
The implementation uses function modifiers to restrict functions to their appropriate roles
(Administrator, Store Owner).  The contract also imports the Ownable contract from open zeppelin. 

### Withdrawal from Contracts
This pattern is used to handle the sales balance of stores.  
As customers make purchases, the total balance is tracked on each store struct and not immediately transferred to the store owner.  The store owner has to explicitly request (pull) for a payment withdrawal. 

### Circuit Breaker / Pausable
This pattern was implemented by importing and inheriting the Pausable contract from open zeppelin.
This allows us to pause various contract functions (ones that modify state) in case of a bug or DOS attack. 

### Fail Early and Loud
This pattern was implemented by using require statement to enforce various preconditions.

### Speed Bump
This pattern was not implemented at this time.  This may be a good pattern to include and combine with the circuit breaker pattern.

### State Machine
This pattern was not used for the Marketplace contract.  The contract does not manage explicit states of a store or item (i.e. active, inactive, etc).  So the State Machine pattern is not needed. 

