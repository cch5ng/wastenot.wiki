## resources related to push notifications

### client

* /src/sw.js

   * make sure all necessary lines are uncommented from the 'push' event listener; sometimes they are commented out to avoid having excess noise during testing

   

### server

* /app/utils/notification_scheduler.js

   * make sure that line 29, cron job sched definition is updated per the environment

   * this script needs to be run manually and separately from the server 