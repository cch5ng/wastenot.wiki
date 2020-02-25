## brainstorm phase

1 on first login, user should get notification to perform mapping (list item to food expiration category)

* user can disable notification or go to the mapping page (settings)

2 when user performs mappings and saves the results (this entire process needs a little more definition like a multi step flow; 1 enter list items; 2 get best mapping matches; 3 confirm mappings or disable expirations for items; 4 save confirmed mappings) then the following should occur

* confirmed results should get saved to the database (how)

* database setting for whether to display internal notification should be set to hide the notification from then on

3 later when the user starts to enter a new shopping list, the following should happen

* if the user is open to get expiration notifications, when the list item gets entered, should use a field like react select (where it auto suggests a saved list item, which has already been mapped to an expiration category) but the user can override and type in a new value (not saved in the db yet)

   * this way the default is to preselect for those list items with a known expiration mapping relationship

   * how to handle the case where there are one or more list items with no mapping relationship?

* when the list items are saved, I want to trigger lookup, calculation and saving of the corresponding expiratin date