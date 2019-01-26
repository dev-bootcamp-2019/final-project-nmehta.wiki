# final-project-nmehta

This is the final project for the 2018-2019 Consensys Ethereum Developer Bootcamp.

The project implements the Marketplace project as described in the final project overview document.

### Overview
The dApp simulates 3 key roles of a simple marketplace.   The user address and role is detected automatically via Metamask and checking the smart contract (Marketplace) to identify assigned role for the user's address. 

The main page for the app when running locally is `http://localhost:3000`

They key functions of the dApp include:

For an Administrator:
- Add addresses to be assigned a Store Owner Role
- View list of addresses that are assigned a role of Store Owner
- View list of addressed that are assigned a role of Administrator

An address cannot be assigned multiple roles (so they are either a Store Owner, Administrator, or Customer)

For a Store Owner:
- Can create stores 
- Can withdraw any sales balance from a store (if balance is > 0)
- Can manage items for a store
  * Add new items
  * Update price and/or quantity for an existing item
  * Delete an existing item

- For a Customer:
An address that is not explicitly an administrator or store owner, defaults to a customer role.

- A customer can view the list of stores. 
- A customer can browse items for a given store.
- A customer can purchase an item (with a specified quantity).

The application monitor for changes to the active account in metamask and will refresh itself up an address change. The refresh will then show the appropriate starting page for the address's role.

### Prerequisites
- Metmask 5.3.1
- Google Chrome 71+
- npm 6.5+
- node 10.15+
- Run on MacOS or VirtualBox VM Ubuntu 16.04

### Installation Steps
1. git clone 




