## Week 5 Assignment for Java Boot Camp

The final branch of this repository contains the work for Week 5 Assignment of Java Bootcamp.  It contains the project files to run a Spring Boot Project, mainly providing the APIs for the requirements provided.  The tasks are listed in : [go to project](https://github.com/katroku/assignment-java-boot-camp/projects/2)

### Requirements
___
* Unable to disclose

### Implementation
___

**APIs To Use** 
|UI Flow No.|Method|Url|Description| Sample Valid Request Body | Sample Valid Response Body|
|:----------|:-----|:--|:----------|:--------------------------|:--------------------------|
|1.|POST|/cashbox/{id}/location|This allows the IoT device to update the location of the car assuming to hold the cashbox. | `{"id":1, "coordinates":[123.4,123.5]}` | `{"id":1, "coordinates":[123.4,123.5]}`|
|2.|POST|/cashbox/{id}|This creates a cashbox object.| `{"id":1}` (minimum data to send)| `{"id":1}` |
|3.|POST|/cashbox/{id}/status|This allows the transportation staff to update the status of the box.| `{\"timestamp\":1.999199802E7,\"location\":1,\"locationStatus\":\"DISPATCHED\"}` | `{\"timestamp\":1.999199802E7,\"location\":1,\"locationStatus\":\"DISPATCHED\"}` |
|4.|POST|/tx/{id}|This allows the banker at a branch to update the amount of cash received from a cashbox with the specified id.| JSON | JSON |
|5.|GET|/cashbox/{id}|This gets a specific cashbox with the specified ID for the dashboard.`Example: /cashbox/0`| - | `{\"id\":0,\"cashList\":[{\"id\":1,\"currency\":{\"id\":444,\"name\":\"DOGE\",\"exchangeRateToBaht\":3000.33},\"amount\":3000.0}],\"sender\":{\"id\":1,\"name\":null,\"address\":null,\"totalCashAtBranch\":[]},\"recipient\":{\"id\":2,\"name\":null,\"address\":null,\"totalCashAtBranch\":[]},\"location\":{\"id\":1,\"coordinates\":[123.4,123.5]},\"statusList\":[{\"timestamp\":1.999199802E7,\"location\":1,\"locationStatus\":\"DISPATCHED\"}],\"timeCreated\":0}` |
|6.|GET|/cashbox|This gets all cashboxes for the dashboard to calculate all the money within the branch. `Example: /cashbox`| - | `[{\"id\":0,\"cashList\":[{\"id\":1,\"currency\":{\"id\":444,\"name\":\"DOGE\",\"exchangeRateToBaht\":3000.33},\"amount\":3000.0}],\"sender\":{\"id\":1,\"name\":null,\"address\":null,\"totalCashAtBranch\":[]},\"recipient\":{\"id\":2,\"name\":null,\"address\":null,\"totalCashAtBranch\":[]},\"location\":{\"id\":1,\"coordinates\":[123.4,123.5]},\"statusList\":[{\"timestamp\":1.999199802E7,\"location\":1,\"locationStatus\":\"DISPATCHED\"}],\"timeCreated\":0}]` |
|7.|GET|/currency/{id} | This gets the exchange rate of the currency with the specified id.| - | `{"id":1,"name":"YEN","exchangeRateToBaht":3.33}` |
|8.|POST|/currency/{id}| This allows FXHub to add or update the currency exchange rate with the specified id via HTTPS Webhook URL.  The id of saved currency record is dictated by the id specified in the url not in the JSON message. | `{"id":144,"name":"YEN", "exchangeRateToBaht":2.33}` | `{"id":144,"name":"YEN", "exchangeRateToBaht":2.33}` if there is no record with the specified id, the controller will create a new record. |

**Entities**
* CashBox
* CashBoxStatus
* Cash
* Address
* Geo
* Branch
* Currency

  
**Dependencies**
* H2 Database
* Spring Web
* Spring Data JPA
* Jackson

**Tests**  
* Entity Repository Tests (Integration Testing)
  * CashBoxRepositoryTest
  * CashBoxStatusRepositoryTest
  * AddressRepositoryTest
  * GeoRepositoryTest
  * CurrencyRepositoryTest
* Api Tests (End-End Testing)
  * CashBoxApiTest
  * CurrencyApiTest



