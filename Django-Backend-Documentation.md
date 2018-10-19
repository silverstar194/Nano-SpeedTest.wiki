Documentation on Django Backend
# API Calls

### /getRandomTransaction
`getSingleTransaction()`

Sends a single transaction from one random location to another.  Returns a transaction hash (ID).

**Attributes**
* None


### /getSingleTransaction
`getSingleTransaction(location1, location2)`

Sends a single transaction from one specified location to another.  Returns a transaction hash (ID).

**Attributes**
* `location1` (String) - required
* `location2` (String) - required




### /getPastStatistics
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
