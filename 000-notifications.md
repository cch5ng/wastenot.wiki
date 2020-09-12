## resources related to push notifications

### client

* /src/sw.js

   * **make sure all necessary lines are uncommented from the 'push' event listener; sometimes they are commented out to avoid having excess noise during testing; mainly the call to `sendNotification()`**

   * make sure the browser is configured to allow notifications

   * ensure that the sw got registered after client login 

* * using env vars to store vapid publicKey

### server

* /app/utils/notification_scheduler.js

   * make sure that line 29, cron job sched definition is updated per the environment

   * this script needs to be run manually and separately from the server 

* /app/utils/pushMessage.js

   * make sure that vapid publicKey, privateKey, subject are being sent (pub key should match on client)

   * using env vars to store vapid publicKey, privateKey, subject
