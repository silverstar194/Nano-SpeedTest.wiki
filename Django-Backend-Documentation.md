Documentation on Django Backend
# API Calls

### POST /Transactions/Random

Sends a single transaction from one random location to another.

**Parameters**
* N/A

**Returns**
* transactionid
* senderid
* receiverid
* amount

### GET /Transactions/{transactionId}

Returns the full detail of a transaction based on the transaction ID.

**Parameters**
* transactionid

**Returns**
* transactionid
* senderid
* receiverid
* amount
* starttime
* endtime
* initiatorip

### GET /Transactions/History/?SenderId={id}&ReceiverId={id}

Returns all information about transaction tests that have been done between two specified locations.

**Attributes**
* SenderID
* ReceiverID

**Returns**
List of:
* transactionid
* senderid
* receiverid
* amount
* starttime
* endtime
* initiatorip

### POST /Transactions/?SenderId=&ReceiverId=

Sends a single transaction from one random location to another.

**Parameters**
* SenderId
* ReceiverId

**Returns**
* transactionid
* senderid
* receiverid
* amount

### POST /Subscribe/?email={emailAddress}

Adds user email address to database.  All users in email database will receive periodic emails about Nano.

**Attributes**
* Email