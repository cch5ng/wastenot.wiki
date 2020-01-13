TBD (see written notes)

1 user creates shopping list

2 user goes shopping, checks off items are they are purchased

* save timestamp per item to BE

? on check change or on save btn press

3 also want to trigger mapping list item to a time to expire

* at some point need to calculate the actual timestamp to expiration (store in db)

4 sched cron job like on the hour

* not clear if use case requires cron vs celery (some kind of event scheduler)

* prioritize email notification

* offer push notification

* not sure about SMS; twilio is not free

