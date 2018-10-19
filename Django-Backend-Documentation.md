Documentation on Django Backend
# API Calls

### POST /Transaction/Random

Sends a single transaction from one random location to another.

**Parameters**
* None

**Returns**
* TransactionId
* SenderId
* ReceiverId
* Amount

### GET /Transaction/Get/?TransactionId={transactionId}

Returns the full detail of a transaction based on the transaction ID.

**Parameters**
* TransactionId

**Returns**
* TransactionId
* SenderId
* ReceiverId
* Amount
* StartTime
* EndTime
* InitiatorIp

### POST /Transaction/History/?
`getPastStatistics(location1, location2)`

Returns all information about transaction tests that have been done between two specified locations.

**Attributes**
* `location1` (String) - required
* `location2` (String) - required




### /subsribeToEmail
`subscribeToEmail(Email)`

Adds user email address to database.  All users in email database will receive periodic emails about Nano.

**Attributes**
* `Email` (String) - required