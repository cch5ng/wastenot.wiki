## FEATURE: Send user notifications when a food is about to expire

## User Stories

After user completes shopping trip they should signal
* what they bought
* when they bought it


Then user should get some notification when a food item is about to expire (1-2 days before)


## Technical Requirements

### Back-End

**storing date/time that a list item was purchased**

* user time zones
* db update (user table, maybe should move to a settings table)
* api (post, get, put)

**mapping a shopping list item to a category of food (for getting expiration date)**

* what data should be saved, where to save it; should this only be saved on an individual user basis or should this be saved on a global basis so the system could be more intelligent about future mappings logic?
* when should the computation happen

**scheduling notifications**

* try first using cron job interfacing with node
* potentially query on the hour to check which notifications are next due
* need to think a little bit more about how to schedule notifications so that they are not considered annoying (opt out choices)

## Front-End
 
**user time zones**

* store timezones (db timezones standard values) as constants file
* write a script, want to store an array of strings 
* implement UI where user can set their time zone (react select)

   * BE request

**mapping a shopping list item to a category of food (for getting expiration date)**

* sketch out the flow for how/when to get the timestamp for item purchased into BE
* choose a rough data source for when foods typically expire
   * https://www.fda.gov/media/101389/download
* ?how to determine whether the person stores food item in refrigerator vs freezer
* update data file to add a hard coded numeric field for how much to increment to the expiration date
* choose the initial method to map between a list item and the line/rule for when that item should expire
* after registration, the user should see an alert message (near header) indicating they should fill out a sample shopping list to map frequently purchased items to food expiration categories (to determine food expiration dates)
* (sample shopping list mapping test) use a crude algorithm that matches the user’s shopping list item name string to the closest substring match out of the list of expiration food categories (want to improve on this later; also need to optimize the algorithm)
* need to figure out when and where (what data) to save for the mappings between shopping list item and food expiration category

**notifications delivery**

* sketch out the flow for how the timing of notifications would work
* determine notification formats (push notification, email, or SMS)
* determine when to start the countdown timer for notification (what should be the trigger)
* start to test out notifications
* later on test different time zones (US)
