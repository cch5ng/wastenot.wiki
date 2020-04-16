## brainstorm

think about how notification timing data should be stored; doesn't have to be solved exactly but should think about what/where data should be stored; 


probably want a notification table and it should reference at least the shopping list list_item_map_guid; 

   * also think it should probably need to consider the timestamp that the list item was checked; 

   * also need to consider the expiration_days value from list_item_map and should store the corresponding expiration date/timestamp


think notifications engine should query this table regularly for upcoming notifications (start with just domestic at some limited intervals; then later consider testing for international times)

**to deliver a notification need the following information**

   * notification recipient (user id)

   * item name

   * to send notification timestamp