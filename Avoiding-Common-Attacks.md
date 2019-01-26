## Reentrancy attacks
The only thing I did here was to do internal state changes before calling msg.sender.transfer.
The Marketplace contract does call any other external contracts. 

I could see where using mutual exclusion could be beneficial (but adds more complexity). 
Mutex locks have not been implemented. 


## Transaction Ordering and Timestamp Dependence
Nothing explicit was implemented to handle this.  In future revisions, I could add a pre-commit/escrow period that first confirms transaction and then deducts items from store. 


## Integer Overflow and Underflow
Using zeppelin's safemath library to protect against overflow and undeflow.


## Denial of Service
Using the withdrawal pattern here, so that for sales of items are tallied on the store and then the store owner requests a withdrawal of the sales balance.  

## Force Sending Ether
In current implementation, we do not directly depend on contract's balance.  We managing balance for each store (using uint variable).  

