Welcome to the aliceblueapi wiki!


This is the main page to help the aliceblue users with api information.

The following features are planned for development. Please do share your comments and wishlist to make this a robust document. 


<h3><dfn title="IG account (of type CFD or spreadbet), against which trades may be made, eg A1960" class="ig-glossary-term">Account</dfn></h3>

/accounts | GET1Returns a list of accounts belonging to the logged-in client. | GET | 1 | Returns a list of accounts belonging to the logged-in client.
-- | -- | -- | -- | --
GET | 1 | Returns a list of accounts belonging to the logged-in client.
/accounts/preferences | GET1Returns account preferences. PUT1Updates account preferences. | GET | 1 | Returns account preferences. | PUT | 1 | Updates account preferences.
GET | 1 | Returns account preferences.
PUT | 1 | Updates account preferences.
/history/activity | GET3Returns the account activity history. GET2Returns the account activity history. | GET | 3 | Returns the account activity history. | GET | 2 | Returns the account activity history.
GET | 3 | Returns the account activity history.
GET | 2 | Returns the account activity history.
/history/activity/{fromDate}/{toDate} | GET1Returns the account activity history for the given date range. | GET | 1 | Returns the account activity history for the given date range.
GET | 1 | Returns the account activity history for the given date range.
/history/activity/{lastPeriod} | GET1Returns the account activity history for the last specified period. | GET | 1 | Returns the account activity history for the last specified period.
GET | 1 | Returns the account activity history for the last specified period.
/history/transactions | GET2Returns the transaction history.  By default returns the minute prices within the last 10 minutes. | GET | 2 | Returns the transaction history.  By default returns the minute prices within the last 10 minutes.
GET | 2 | Returns the transaction history.  By default returns the minute prices within the last 10 minutes.
/history/transactions/{transactionType}/{fromDate}/{toDate} | GET1Returns the transaction history for the specified transaction type and given date range. | GET | 1 | Returns the transaction history for the specified transaction type and given date range.
GET | 1 | Returns the transaction history for the specified transaction type and given date range.
/history/transactions/{transactionType}/{lastPeriod} | GET1Returns the transaction history for the specified transaction type and period. | GET | 1 | Returns the transaction history for the specified transaction type and period.
GET | 1 | Returns the transaction history for the specified transaction type and period.

Account
[/accounts](https://labs.ig.com/rest-trading-api-reference/service-detail?id=619)	
GET	1	Returns a list of accounts belonging to the logged-in client.
[/accounts/preferences](https://labs.ig.com/rest-trading-api-reference/service-detail?id=597)	
GET	1	Returns account preferences.
PUT	1	Updates account preferences.
[/history/activity](https://labs.ig.com/rest-trading-api-reference/service-detail?id=609)	
GET	3	Returns the account activity history.
GET	2	Returns the account activity history.
[/history/activity/{fromDate}/{toDate}](https://labs.ig.com/rest-trading-api-reference/service-detail?id=605)	
GET	1	Returns the account activity history for the given date range.
[/history/activity/{lastPeriod}](https://labs.ig.com/rest-trading-api-reference/service-detail?id=615)	
GET	1	Returns the account activity history for the last specified period.
[/history/transactions](https://labs.ig.com/rest-trading-api-reference/service-detail?id=591)	
GET	2	Returns the transaction history. By default returns the minute prices within the last 10 minutes.
[/history/transactions/{transactionType}/{fromDate}/{toDate}](https://labs.ig.com/rest-trading-api-reference/service-detail?id=601)	
GET	1	Returns the transaction history for the specified transaction type and given date range.
[/history/transactions/{transactionType}/{lastPeriod}](https://labs.ig.com/rest-trading-api-reference/service-detail?id=623)	
GET	1	Returns the transaction history for the specified transaction type and period.





/confirms/{dealReference} | GET1Returns a deal confirmation for the given deal reference. | GET | 1 | Returns a deal confirmation for the given deal reference.
-- | -- | -- | -- | --
GET | 1 | Returns a deal confirmation for the given deal reference.
/positions | GET2Returns all open positions for the active account. GET1Returns all open positions for the active account. | GET | 2 | Returns all open positions for the active account. | GET | 1 | Returns all open positions for the active account.
GET | 2 | Returns all open positions for the active account.
GET | 1 | Returns all open positions for the active account.
/positions/{dealId} | GET2Returns an open position for the active account by deal identifier. GET1Returns an open position for the active account by deal identifier. | GET | 2 | Returns an open position for the active account by deal identifier. | GET | 1 | Returns an open position for the active account by deal identifier.
GET | 2 | Returns an open position for the active account by deal identifier.
GET | 1 | Returns an open position for the active account by deal identifier.
/positions/otc | DELETE1Closes one or more OTC positions POST2Creates an OTC position. POST1Creates an OTC position. | DELETE | 1 | Closes one or more OTC positions | POST | 2 | Creates an OTC position. | POST | 1 | Creates an OTC position.
DELETE | 1 | Closes one or more OTC positions
POST | 2 | Creates an OTC position.
POST | 1 | Creates an OTC position.
/positions/otc/{dealId} | PUT2Updates an OTC position. PUT1Updates an OTC position. | PUT | 2 | Updates an OTC position. | PUT | 1 | Updates an OTC position.
PUT | 2 | Updates an OTC position.
PUT | 1 | Updates an OTC position.
/positions/sprintmarkets | GET2Returns all open sprint market positions for the active account. GET1Returns all open sprint market positions for the active account. POST1Creates a sprint market position. | GET | 2 | Returns all open sprint market positions for the active account. | GET | 1 | Returns all open sprint market positions for the active account. | POST | 1 | Creates a sprint market position.
GET | 2 | Returns all open sprint market positions for the active account.
GET | 1 | Returns all open sprint market positions for the active account.
POST | 1 | Creates a sprint market position.
/workingorders | GET2Returns all open working orders for the active account. GET1Returns all open working orders for the active account. | GET | 2 | Returns all open working orders for the active account. | GET | 1 | Returns all open working orders for the active account.
GET | 2 | Returns all open working orders for the active account.
GET | 1 | Returns all open working orders for the active account.
/workingorders/otc | POST2Creates an OTC working order. POST1Creates an OTC working order. | POST | 2 | Creates an OTC working order. | POST | 1 | Creates an OTC working order.
POST | 2 | Creates an OTC working order.
POST | 1 | Creates an OTC working order.
/workingorders/otc/{dealId} | DELETE2Deletes an OTC working order. DELETE1Deletes an OTC working order. PUT2Updates an OTC working order. PUT1Updates an OTC working order. | DELETE | 2 | Deletes an OTC working order. | DELETE | 1 | Deletes an OTC working order. | PUT | 2 | Updates an OTC working order. | PUT | 1 | Updates an OTC working order.
DELETE | 2 | Deletes an OTC working order.
DELETE | 1 | Deletes an OTC working order.
PUT | 2 | Updates an OTC working order.
PUT | 1 | Updates an OTC working order.



[/confirms/{dealReference}](https://labs.ig.com/rest-trading-api-reference/service-detail?id=612)	
GET	1	Returns a deal confirmation for the given deal reference.
[/positions](https://labs.ig.com/rest-trading-api-reference/service-detail?id=611)	
GET	2	Returns all open positions for the active account.
GET	1	Returns all open positions for the active account.
[/positions/{dealId}](https://labs.ig.com/rest-trading-api-reference/service-detail?id=607)	
GET	2	Returns an open position for the active account by deal identifier.
GET	1	Returns an open position for the active account by deal identifier.
[/positions/otc](https://labs.ig.com/rest-trading-api-reference/service-detail?id=608)	
DELETE	1	Closes one or more OTC positions
POST	2	Creates an OTC position.
POST	1	Creates an OTC position.
[/positions/otc/{dealId}](https://labs.ig.com/rest-trading-api-reference/service-detail?id=593)	
PUT	2	Updates an OTC position.
PUT	1	Updates an OTC position.
[/positions/sprintmarkets](https://labs.ig.com/rest-trading-api-reference/service-detail?id=598)	
GET	2	Returns all open sprint market positions for the active account.
GET	1	Returns all open sprint market positions for the active account.
POST	1	Creates a sprint market position.
[/workingorders](https://labs.ig.com/rest-trading-api-reference/service-detail?id=621)	
GET	2	Returns all open working orders for the active account.
GET	1	Returns all open working orders for the active account.
[/workingorders/otc](https://labs.ig.com/rest-trading-api-reference/service-detail?id=599)	
POST	2	Creates an OTC working order.
POST	1	Creates an OTC working order.
[/workingorders/otc/{dealId}](https://labs.ig.com/rest-trading-api-reference/service-detail?id=592)	
DELETE	2	Deletes an OTC working order.
DELETE	1	Deletes an OTC working order.
PUT	2	Updates an OTC working order.
PUT	1	Updates an OTC working order.