## Week 1 Assignment for Java Boot Camp

The week 1 branch of this repository contains the work for Week 1 Assignment of Java Bootcamp.  It contains the project files to run a Spring Boot Project, mainly providing the APIs for the UI flow provided in the requirements.  The tasks are listed in : [go to project](https://github.com/katroku/assignment-java-boot-camp/projects/1)

### Requirements
___
* [Week 1 :: Design and Develop RESTful API with Spring Boot](https://github.com/up1/assignment-java-boot-camp/wiki/Week-01)

**UI Flow Requirement**  

The UI Flow starts with a user searching for an item on an e-commerce website and ends with the user receiving a summary of their purchase.

|UI Flow       |Web Page| Page gets/updates data from/to the server|
|:-------------|:-----------|:---------------------------|
|1. Search product by name| Product search result|1. page gets a list of products that can be specified by a name|
|2. Choose a product| - | - |
|3. Show product detail| Individual product page |1. page gets a product's details|
|4. Add product to basket| - |1. page updates the user's cart|
|5. Show data in basket| User basket page |1. page gets the user's cart|
|6. Checkout| - | - | 
|7. Shipping| Checkout page with shipping form |1. page updates user's address|
|8. Payment| Checkout page with payment form |1. page gets possible payment links|
|9. Confirm to order| - |1. page updates user's payment info to 3rd party payment API  2. page gets response from 3rd party payment API |
|10. Summary| Payslip summary page | 1. page displays the payment details |

###Implementation
___

**APIs To Use** 
|UI Flow No.|Method|Url|Description| Sample Valid Request Body | Sample Valid Response Body|
|:----------|:-----|:--|:----------|:--------------------------|:--------------------------|
|1.|GET|/catalogs/{name}|This returns a list of products in from a catalog name so it can appear in search. `Example: /catalogs/Adidas%20NMD`| - | JSON|
|3.|GET|/products/{id}|This returns a product's details as a JSON object. `Example: /products/1`| - | JSON |
|4.|PUT|/users/{id}|This updates the user's cart with the product| JSON | JSON |
|5.|GET|/users/{id}/cart|This gets the user's current cart| | JSON |
|7.|PUT|/users/{id}|This updates the user's address| JSON | JSON |
|8.|GET|/payment/{id}|This gets the possible payment choices| | JSON |
|9.|POST|/payment/{id}/users/{id}|This posts user's information to 3rd party payment API| JSON | JSON |
|9.|PUT|/users/{id}|If payment is successful, this updates the user's cart with the product.  This should also reduce the stock of the product.| JSON | JSON |
|8.|GET|/users/{id}/purchases/{id}|This gets the payment detail| | JSON |  

**Entities**
* Product
* Catalog
* User
  * Cart should a class within the User entity as 1 user should only have 1 cart anyway
* Purchase (represents a transaction)


**Current Implementation**
* The application initiates with 3 unique products and 1 catalog object.

  
**Dependencies**
* H2 Database
* Spring Web
* Spring Data JPA
* Contract Stub Runner

**Tests**  
* No tests have been done




