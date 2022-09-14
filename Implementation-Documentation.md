# Diagram
![Architecture](https://user-images.githubusercontent.com/108682233/185612418-43ff6bda-4f18-437d-b012-ec7b84e6c092.png)

# External API Communication
## Api Communicator Interface
Each api communicator (coingecko, coinmarketcap, etc.) implements the ApiCommunicator Interface.
## ApiHolder
This class aggregates every implemented api communicator and makes it really easy to implement more communicators in the future
The order of providers is dictated by the Api Provider Enum
## Api Communicator Facade Implementation
### Api communicators are implemented in the following format:
 - [providername]Facade is a facade that extends ApiCommunicatorFacadeTemplate and implements methods from the IApiMethods Interface.
 - [providername]Client is used for communication between the facade and the provider.
 - [providername][Method]Builder is used for parsing the result from the client to models.
 - [providername]FieldNameMapper is a collection of field names in the response jsons from providers.
 - [providername]Translator is a class used for translation from symbols to whatever the provider needs.
 - The providers name is in ApiProviderEnum.
### Implementing a new method
 - Add the header to IApiMethods interface.
 - Add the method to ApiCommunicatorMethodEnum.
 - Add the method to ApiHolder.
 - Add the method call to ApiCommunicatorFacadeTemplate#executeMethod
 - Implement the method for all api providers.
# Services
## Cache
When a user requests data they don't get the answer directly from the database, but from the cache. This improves the performance of the application.
Right now it's reset every second, but ideally it would reset based on events emitted by the crud service (SIB-142).
## DatabaseUpdater
 - Every ~1.5 second gets top n coins and uses crud service to update the current quote of the coins (price, mc, 24hvol, deltas).
 - Every 5 minutes uses crud service to update the charts of all coins.
 - Methods:
  * currentQuoteUpdates() 
    runs every 1500 ms 
    returns: boolean
  * chartUpdate() 
     runs every 5000 ms 
     returns: boolean
## MongoInit
The class responsible for initiating the database. 
1. Gets top n coins.
2. for each coin gets 7 days sparkline.
3. for each coin gets coin info.
uses coingecko since it's api is minute based vs month based cmc.
## CRUD
 - For now the Queries class implements three Interfaces - get create and update. This will be rewritten as CQRS (SIB-143)
 - Uses MongoTemplate to communicate with the mongo database
# Controller
Uses hibernate validator to validate the requests.
Uses Cache Service to get the response.
# Environment Post Processors
## SecretsPostProcessor
It's a type of custom **EnvironmentPostProcessor** that decrypts encrypted configuration properties before application start. In order to get SecretsPostProcessor to work provide:
* `secret.key` - 192 bits long (ends with equivalent of == symbols ascii codes)
* `secret.iv` - 128 bits long
### How to add a secret
1. Populate a secret property with encrypted value
2. Add property name to **secret.properties** property, which is a space separated list of values, to notify SecretsPostProcessor that the property is a secret and needs to be decrypted
### Log message types 
* `[INFO] "Successfully decrypted all properties"` - all values were found and successfully decrypted
* `[WARN] "Can't decrypt N properties [ property_1 ... property_N ]"` - at least one value was not successfully decrypted
* `[WARN] "Can't find N properties [ property_1 ... property_N ]"` - at least one value was not found
* `[WARN] "Can't fetch decrypted properties into configuration"` - problems during reading properties string occured
* `[ERR] "Can't find secret key and/or iv"`  - no key or iv configuration variables provided