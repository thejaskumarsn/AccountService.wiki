# Welcome to the AccountService wiki!

## # This is a Java/Scala Test for Revolut. The test states as below:

Design and implement a RESTful API (including data model and the backing implementation) for money
transfers between internal users/accounts.
Explicit requirements:
1 ­ keep it simple and to the point (e.g. no need to implement any authentication, assume the APi is invoked
by another internal system/service)
2 ­ use whatever frameworks/libraries you like (except Spring, sorry!) but don't forget about the requirement
#1
3 ­ the datastore should run in­memory for the sake of this test
4 ­ the final result should be executable as a standalone program (should not require a pre­installed
container/server)
5 ­ demonstrate with tests that the API works as expected
Implicit requirements:
1 ­ the code produced by you is expected to be of good quality.
2 ­ there are no detailed requirements, use common sense.
Please put your work on github or bitbucket.

## Solution:

### The API is designed using the below technologies:

* Maven
* Java 8
* Jersey REST
* Jetty
* Rest-assured

This is a maven based standalone application which exposes API's for account related transactions. The accounts model is kept simple and also the logic for transactions. The application runs on Jetty which is internal and has in-memory map for holding data. 

**There are 5 REST API's exposed as below:**
1. AddAccount - This is for creating a new account.
2. GetAllAccounts - This returns a list of all the accounts.
3. GetAccount - Returns a single account based on customer name.
4. GetAmount - Returns the account balance for a customer.
5. Transfer Amount - Transfers amount from one account to another.

**To run the application execute the JAR in the target folder:**
java -jar AccountService-0.0.1-SNAPSHOT.jar

This starts up the application running on port 8080 and is ready to accept the requests. The base URI will be: 

http://localhost:8080


The services can be invoked using any REST client or using PostMan. The URL and the request parameters are:

**AddAccount:**
URL: http://localhost:8080/account/addAccount
POST request object:
{
  "accountName": "Rob",
  "accountBalance": 10000
}
Response: If the account is successfully created then a HTTP code 200 is sent with response body: 'Account Created'. If the account exists, the the body says that the 'Account exists'.

**GetAllAccounts:**
URL: http://localhost:8080/account/getAllAccounts
GET request
Response: Returns a list of accounts. If no account exists then an empty list.

**GetAccount:**
URL: http://localhost:8080/account/getAccount
GET request
Response: Returns account details for the customer name. If no account exists then an empty list.

**AddAccount:**
URL: http://localhost:8080/account/addAccount
POST request object:
{
  "fromAccountName": "Kumar2",
  "toAccountName": "Kumar1",
  "amount": 500
}
Response: If insufficient balance then it is sent back in response body.

There are JUnit test cases written using rest assure for testing the amount transfer.

