948p

* just got the login to render again, but there are some console log errors that look off and I think some issue with the store and useSelector from the ShoppingLists view (maybe other components)


------

files to convert to typescript

* index.js
* App.js
* /Settings/settingsSlice.js
* /ShoppingLists/shoppingListsSlice.js
* /utils/* (many files, 7-10)
   * X-utils.js
   * parseTimezones.js
   * X-http_requests.js
      * needs test around the push notification related requests
      * https://www.typescriptlang.org/docs/handbook/2/functions.html#parameter-destructuring
   * expiration_dates.js
   * X-db_timezone.js
   * map_expiration_dates.js
* App
* index
* 3 *Slice.js files
* clean up all of the errors

---
look at handling error on fetch using async/await
   * actual error
   * contrived error (url bad)

---
something broke relative to the store

useSelector on ShoppingLists broke

https://redux.js.org/usage/usage-with-typescript

---
071521 150p

looked briefly like delete lists was not working but could not reproduce, now working consistently

---
resc

https://github.com/reduxjs/cra-template-redux-typescript

* look at their store and also index.js especially

https://github.com/microsoft/TypeScript/issues/ 30473



