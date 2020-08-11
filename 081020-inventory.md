## bug on trying to save mapping

think it was POST to http://localhost:3000/api/listItemMap/add

* need to update every instance of db connection to use the new Client

```
listening on port 3000
connected
executed query {
  text: 'SELECT id, "emailHash", "sessionId" from wastenot_user WHERE ("emailHash"=$2 AND "sessionId"=$1)',
  duration: 362,
  rows: 1
}
executed query {
  text: 'SELECT id, "emailHash", "sessionId" from wastenot_user WHERE ("emailHash"=$2 AND "sessionId"=$1)',
  duration: 400,
  rows: 1
}
executed query {
  text: 'UPDATE wastenot_user SET push_subscription=$1 WHERE "emailHash"=$2',
  duration: 373,
  rows: 1
}
executed query {
  text: 'SELECT  mapped_items_to_categories FROM setting WHERE user_id=$1',
  duration: 144,
  rows: 1
}
executed query {
  text: 'SELECT name, guid FROM list WHERE type = $1 AND "owner_id" = $2',
  duration: 155,
  rows: 0
}
executed query {
  text: 'SELECT id, "emailHash", "sessionId" from wastenot_user WHERE ("emailHash"=$2 AND "sessionId"=$1)',
  duration: 370,
  rows: 1
}
executed query {
  text: 'UPDATE setting SET mapped_items_to_categories=true WHERE user_id=$1',
  duration: 164,
  rows: 1
}
executed query {
  text: 'SELECT id, "emailHash", "sessionId" from wastenot_user WHERE ("emailHash"=$2 AND "sessionId"=$1)',
  duration: 359,
  rows: 1
}
executed query {
  text: 'INSERT INTO list_item_map (name, expiration_ms, user_id, skip_notification, guid) VALUES ($1, $2, $3, $4, $5) RETURNING name',
  duration: 167,
  rows: 1
}
/Users/carolchung/programming/projects/wastenot/server/databasePool.js:33
      console.log('executed query', { text, duration, rows: res.rowCount })
                                                                ^

TypeError: Cannot read property 'rowCount' of undefined
    at /Users/carolchung/programming/projects/wastenot/server/databasePool.js:33:65
    at Object.callback (/Users/carolchung/programming/projects/wastenot/server/node_modules/pg-pool/index.js:345:16)
    at PendingItem.queueCallback [as callback] (/Users/carolchung/programming/projects/wastenot/server/node_modules/pg-pool/index.js:177:18)
    at /Users/carolchung/programming/projects/wastenot/server/node_modules/pg-pool/index.js:237:23
    at Connection.connectingErrorHandler (/Users/carolchung/programming/projects/wastenot/server/node_modules/pg/lib/client.js:213:14)
    at Connection.emit (events.js:315:20)
    at /Users/carolchung/programming/projects/wastenot/server/node_modules/pg/lib/connection.js:109:10
    at Parser.parse (/Users/carolchung/programming/projects/wastenot/server/node_modules/pg-protocol/dist/parser.js:40:17)
    at Socket.<anonymous> (/Users/carolchung/programming/projects/wastenot/server/node_modules/pg-protocol/dist/index.js:8:42)
    at Socket.emit (events.js:315:20)
[nodemon] app crashed - waiting for file changes before starting...
```

## todo testing

**results**

* issue: no produce

* issue: no dairy

* enter my shopping list from last weekend

   * figure out how many items get mapped to expiration category

   * which ones have no mapping

   * which ones actually have a mapping but just don't have an explicit match

## big items (core functionality)

* missing terms and agreements; no liability for the use of data

   * user should not be able to register without OK on terms and agreements

   * look at mit license; check if there is something else I should use

* try test my current shopping list (from last weekend)

   * issue is I don't have enough categories; https://www.foodsafety.gov/keep-food-safe/foodkeeper-app

   * other issue is how to recognize what people probably mean even if it is not 100% match

      * is this a search problem? is this an nlp problem

* also think the algorithm for finding best matching category is not great

   * not exactly sure what is wrong with it but when there are 2 close matches I'm not sure that the best category gets matched


## small items (core functionality)

* basic registration (not really great); add password confirm

   * add data validation

   * add return error from server

* basic login

   * add data validation

   * add return error from server


## nice to have functionality

* auth via google

* auth via facebook