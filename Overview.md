This is the final project for the 2018-2019 Consensys Ethereum Developer Bootcamp.

The project implements the Marketplace project as described in the final project overview document.

### Overview
The dApp simulates 3 key roles of a simple marketplace.   The user address and role is detected automatically via Metamask and checking the smart contract (Marketplace) to identify assigned role for the user's address. 

The main page for the app when running locally is `http://localhost:3000`

They key functions of the dApp include:

**Administrator Role**
- Add addresses to be assigned a Store Owner Role
- View list of addresses that are assigned a role of Store Owner
- View list of addressed that are assigned a role of Administrator

An address cannot be assigned multiple roles (so they are either a Store Owner, Administrator, or Customer)

**Store Owner**
- Can create stores 
- Can withdraw any sales balance from a store (if balance is > 0)
- Can manage items for a store
  * Add new items
  * Update price and/or quantity for an existing item
  * Delete an existing item

**Customer**

An address that is not explicitly an administrator or store owner, defaults to a customer role.

- A customer can view the list of stores. 
- A customer can browse items for a given store.
- A customer can purchase an item (with a specified quantity).

The application monitor for changes to the active account in metamask and will refresh itself up an address change. The refresh will then show the appropriate starting page for the address's role.

***

### Prerequisites
- Metmask 5.3.1
- Ganache 1.2.3+
- Google Chrome 71+
- npm 6.5+
- node 10.15+
- Run on MacOS or VirtualBox VM Ubuntu 16.04

### Installation Steps
1. git clone git@github.com:dev-bootcamp-2019/final-project-nmehta.git
2. cd [project directory]
3. npm install
4. Run ganache on port 8545
5. Metmask connected to local ganache and configured at least 3 accounts (one for each role).
6. Compile contracts: `npm run compile (this also runs solium lint)`
7. Test contracts: `npx run truffle test`
8. Migrate contracts: `npx runt truffle migrate --reset`
9. Run lite-server: `npm run web`
10. Test on http://localhost:3000






