# Diagram
![Architecture](https://user-images.githubusercontent.com/108682233/185612418-43ff6bda-4f18-437d-b012-ec7b84e6c092.png)

# External API Communication
## Api Communicator Interface
Each api communicator (coingecko, coinmarketcap, etc.) implements the ApiCommunicator Interface.
## ApiHolder
This class aggregates every implemented api communicator and makes it really easy to implement more communicators in the future
The order of providers is dictated by the Api Provider Enum
## Implementing a new api
New Api communicators should be implemented in the following format:
 - [providername]ApiCommunicator is a facade that must implement the ApiCommunicator Interface
 - [providername]Client is used for communication between the facade and the provider and should use the ApiClient
 - [providername]Parser is used for parsing the result from the client to dtos. SIB-122 refactors this to use the builder pattern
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