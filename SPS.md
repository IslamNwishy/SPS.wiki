#  Secure Procurement System
## Project Idea
An E-procurement system or purchasing system allows organizations to automate the process of purchasing goods/services and maintaining inventory. It helps manage all the procurement-related processes, such as Sending purchase requisitions, Generating purchase orders, Selecting and managing vendors, Approving delivered goods/services, Reviewing invoices. Using blockchain to increase security, transparency and accountability.
## Table of contents
- [Secure Procurement System](#secure-procurement-system)
  * [Project Idea](#project-idea)
  * [Table of contents](#table-of-contents)
  * [Features & generated SDK](#features---generated-sdk)
    + [Admin](#admin)
    + [Offer](#offer)
    + [Order](#order)
    + [Order State](#order-state)
    + [Organization](#organization)
    + [Organization Department](#organization-department)
    + [Organization User](#organization-user)
    + [Seller](#seller)
    + [Network Methods](#network-methods)
  * [Frameworks](#frameworks)
  * [Tools](#tools)
  * [Workflow](#workflow)
  * [Membership service provider & certification authority](#membership-service-provider---certification-authority)
  * [Ledger](#ledger)
  * [License](#license)
## Features & generated SDK 
### Admin
   - Set logging level on rest server
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/admin.png)
### Offer
  - Find all instances of the model matched by filter from the data source.
  - Create a new instance of the model and persist it into the data source.
  - Find a model instance by {{id}} from the data source.
  - Check whether a model instance exists in the data source.
  - Replace attributes for a model instance and persist it into the data source.
  - Delete a model instance by {{id}} from the data source.
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/offer.png)
### Order
  - Find all instances of the model matched by filter from the data source.
  - Create a new instance of the model and persist it into the data source.
  - Find a model instance by {{id}} from the data source.
  - Check whether a model instance exists in the data source.
  - Replace attributes for a model instance and persist it into the data source.
  - Delete a model instance by {{id}} from the data source.
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/order.png)
### Order State
  - Find all instances of the model matched by filter from the data source.
  - Create a new instance of the model and persist it into the data source.
  - Find a model instance by {{id}} from the data source.
  - Check whether a model instance exists in the data source.
  - Replace attributes for a model instance and persist it into the data source.
  - Delete a model instance by {{id}} from the data source.
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/orderState.png)
### Organization
  - Find all instances of the model matched by filter from the data source.
  - Create a new instance of the model and persist it into the data source.
  - Find a model instance by {{id}} from the data source.
  - Check whether a model instance exists in the data source.
  - Replace attributes for a model instance and persist it into the data source.
  - Delete a model instance by {{id}} from the data source.
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/org.png)
### Organization Department
  - Find all instances of the model matched by filter from the data source.
  - Create a new instance of the model and persist it into the data source.
  - Find a model instance by {{id}} from the data source.
  - Check whether a model instance exists in the data source.
  - Replace attributes for a model instance and persist it into the data source.
  - Delete a model instance by {{id}} from the data source.
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/dep.png)
### Organization User
  - Find all instances of the model matched by filter from the data source.
  - Create a new instance of the model and persist it into the data source.
  - Find a model instance by {{id}} from the data source.
  - Check whether a model instance exists in the data source.
  - Replace attributes for a model instance and persist it into the data source.
  - Delete a model instance by {{id}} from the data source.
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/orgUser.png)
### Seller
  - Find all instances of the model matched by filter from the data source.
  - Create a new instance of the model and persist it into the data source.
  - Find a model instance by {{id}} from the data source.
  - Check whether a model instance exists in the data source.
  - Replace attributes for a model instance and persist it into the data source.
  - Delete a model instance by {{id}} from the data source.
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/seller.png)
### Network Methods
  - Get all Historian Records from the Historian
  - Get the specified Historian Record from the Historian
  - Get all identities from the identity registry
  - Get the specified identity from the identity registry
  - Revoke the specified identity
  - Bind an identity to the specified participant
  - Issue an identity to the specified participant
  - Test the connection to the business network
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/method.png)
## Frameworks
- Hyper ledger Fabric
  - Permission network: Accessibility is based on privileges given by main user.
  - Authentication: known identities
  - Access control: role assigned restrictions
  - Transaction Validations: Carried  out by subset of participants
  - Confidential transactions: Visibility of transaction is restricted to certain users
  - Programmable: Chain code that automates the business process; written using javascript
- Django DB
  - As a wrapper for the requests to blockchain.
- Hyper ledger Composer REST server
  - Used to generate a REST API from a deployed blockchain network.

## Tools
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/tools.png)
## Workflow
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/workflow.png)
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/workflow2.png)
## Membership service provider & certification authority
We use X509 certificates for everything on the network where nodes, peers, organizations and participants have certificates used for authorization.
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/mem.png)
###Certification Authority
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/cert.png)
## Ledger 
We have 2 ledgers within each organization; a state ledger for peers and a transaction log for each origination. This ensures transparency since levelDb, that is the database used does not support updates or deleting of any of the logs.
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/ledger.png)
## License 
We can use any Apache License 2.0 licensed software in our commercial products for free.  
![alt text](https://raw.githubusercontent.com/islamnwishy/sps/master/screenshots/license.png)