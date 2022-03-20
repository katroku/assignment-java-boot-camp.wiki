## Week 5 Assignment for Java Boot Camp

The final branch of this repository contains the work for Week 5 Assignment of Java Bootcamp.  It contains the project files to run a Spring Boot Project, mainly providing the APIs for the requirements provided.  The tasks are listed in : [go to project](https://github.com/katroku/assignment-java-boot-camp/projects/2)

### Requirements
___
* Unable to disclose

**System Context Diagram**  

desc.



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
* CashBox


**Current Implementation**
* start with ?

  
**Dependencies**
* H2 Database
* Spring Web
* Spring Data JPA

**Tests**  
* No tests have been done



