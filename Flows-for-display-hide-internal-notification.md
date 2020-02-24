currently there is just one internal notification; after user logs in they should see a reminder at top layer of app letting them know they haven't done the mapping test (list item to expiration category mapping)

right now state is stored at 2 levels

* global (database); where default is set to display the notification

* session (react hook); where default is set to display the notification

------

these are the potential flows

1 user gets notification and chooses to close the notification => toggles the session state

2 user gets notification and chooses to close the notification => toggles the session state

   * additionally select checkbox saying they want to hide notification in the future => make change on db

3 user gets notification and chooses to go to the page with the mapping test => toggles session state

4 user gets notification and chooses to go to the page with the mapping test => toggles session state

   * then completes and saves the mapping test => make change on db; the notification is already hidden for remainder of cur session but on next session, the db setting will be picked up and the notification will be hidden from global state

5 user gets notification and chooses to go to the page with the mapping test => toggles session state

   * then does not complete or save the mapping test => since no db change is made, on next session the notification would display again