# Welcome to the Hyperledger Tutorial.

## What is Hyperledger?
- Hyperledger is a decentralized wallet that allows different "Marbles", these are known as assests (this could be data, house, car any type of value within a transaction). 

## How does Hyperledger work?
  * Let's imagine that we have 2 organizations
    1. Fry Factory and Potato Farm
       * Both of these organizations need to make sure that they can secure orders between each other 
         1. To secure these orders they will use something called SDK's (Software development kits)
             - This will trigger a "proposal" to alert someone or a "peer"
                * Within these organizations are people that work and talk with each other
                  * We'll call these peers
                  * Each peer will have their own physical copy of a ledger within the blockchain
         2. Once a peer(s) accepts the proposal
            - The proposal will respond with an endorsement back to the SDK WITH A KEY!!!
               * "Hey bud I got word that you need some potatoes. To make sure no one steals them. Here is a secret password only you and I will use."
         3. The SDK will (Package it up real nice for the orderer) then send a invocation request to the orderer
            - This is really important
             1. The orderer will verify all the crypto materials
                - Verify's the policies between the Fry factory and the Farmer
                - If the orderer notices that all the rules are not satisfied. It will disconnect from the chain and won't proceed with the transaction. 
                  1. You can go back and see what happened in the ledger to determine with the transaction didn't push through. All the information is stored on the ledger, but it won't change the state of the ledger. 
                  2. This is why it is so important because you can easily audit this ledger. 
         4. Once the orderer verifies the that all the crypto materials are a match. 
             - It will then send the invocation back to ALL of the peers stating that there is a valid transaction. 
                - Please apply it to the ledger. 
             - Important to note that the orderer decides which process will happen first to make sure that the rules are satisfied.  
         5. Both orderers for the organizations are the ones that make sure everything is communicating correctly and that nothing is mismatched. 
            - Each organization will take care of their own ordering system to make sure that their own system isn't compromised. 
- This model is specifically really good at making sure that double spending won't happen. 
### This is a basic way of how hyperledger fabric works

## Build the Blockchain (Conceptually)
1. Let's build a blockchain app in Hyperledger Composer
   1. To start we're going to be conceptually talking about the layers to the blockchain model
      1. It starts with the _Hyperledger Fabric_
          * This is the technical network that the application will be built on top of
             * This contains the Key Value: store, chaincode, peers and consensus 
      2. The next layer is the _Business Network_    
          * This contains all of the participants, identity, assets, registries and transactions {events} & {links}
      3. You're going to have registries that will reside in the _Business Network_
          * The registries will communicate with each other based upon the rules provided
             * Example: If someone is looking to sell their car. 
                  1. They place the car into the vehicle registry. 
                      * This vehicle registry will then communicate the new data over to another registry called listing registry
                  2. The listings registry is where buyers can view the vehicles information and bid against other buyers.
                  3. The auctioneer can also view and finalize the highest bidder from this registry.

## Building a Hyperledger APP (Step by Step - Quick Spin up) 
### -> [Video Demonstation Here](https://www.youtube.com/watch?v=t5wZvmZGuAY)
1. Go to the playground docs and make sure your machine has all of the necessary prerequisites. 
2. Now you want to make sure that you have the Composer CLI and the git clone installed. 
   1. The install will take a moment
   2. The install will check to see what version your on and 
      1. It will start a local Hyperledger Fabric
      2. Then it will deploy a very simple Digital Property Network
      3. Once successful, then it will show the basic properties of the Business Network
3. Run the command ```docker ps -a ```
   1. It will show all the containers that your currently operating on the machine
      1. It will show the member services which shows you who is allowed on the fabric
      2. A single Peer which will allow a single entry point into the fabric
      3. Hyperledger chain container, this is where the network is actually executing
         1. This is where we will write our logic
COMMENT: If you would like a slightly more visual way, download and run (kitematic (Beta)- this will install and run Docker on your machine)
* You can see the containers on the left hand side and you can click on the individual containers and view all of the logs within that container
## Building a Hyperledger APP (Step by Step From Scratch) 
1. So, now we have a Fabric running and now we've deployed one _Business Network_ already
   1. Lets create one from scratch 
2. Let's jump into the Hyperledger Playground
   1. [Hyperledger Playgound](https://composer-playground.mybluemix.net)
      1. Once you get to this page, click on "_Let's Blockchain_"
      2. Here you're going to see the basic layout of a business network
      3. On the left side, you will see all of the available files for the "_Business Network_" model
3. There should be four types of files
   1. The Readme.md
   2. The Model File
      1. This is where your assets, participants and transactions will be defined
   3. The Script File
      1. This is where your logic of the application will go
   4. This is Access control file
      1. This is where you will allow all of your permissions to reside
4. We want to create a Digital Bank (Because they're so popular)
   1. One of the main assets that a Bank needs to keep track of is the bank account itself
   2. Within the Model File
      1. Define the "_Account Asset_"
         * When you're finished it should look like this
```/**
 * Sample business network definition.
 */
namespace org.acme.sample

asset Account identified by accountId {
 o String accountId
 --> Customer owner
 o Double balance
}

participant Customer identified by customerId {
 o String customerId
 o String firstName
 o String lastName
}

transaction AccountTransfer {
 o String AccountTransfer
 --> Account from 
 --> Account to
 o Double amount
} 
```
* You file should have an: 
  1. Account
     1. The owner of the account 
     2. The account must have a balance
  2. Customer should have it's own ID, as well as a First name and Last
  3. When there is a transfer of money from one account to another account
     1. There needs a transaction ID (this is automatically done for us)
        * The documentation states that there isn't a need to define a transactionId b/c they do that for you already
     2. You need to identify that a value will transfer out of one account and into another
        1. There is a From Account
        2. Transferred into the To Account
        3. Then you need to specify the amount being transferred
  4. Now we need to update within browser (Click the update button)
5. Now in the top of the GUI you should see two tabs
  1. One that says "_Define_"
  2. One that says "_Test_"
     1. Click on the one that says "_Test_"
     2. You will notice that this is essentially the schema for your database
        1. Here you will see on the left side of the page where you've defined your "_Account, Customer, Transactions(AccountTransfer)_" because you modeled them in the network
        2. Now you will notice that there aren't any instances yet
           * This is because you haven't created any yet. Before we do so. We must write the logic for the Business Network first. 


## Hyperledger Playground
