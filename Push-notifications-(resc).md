## video

* https://www.youtube.com/watch?time_continue=25&v=_dXBibRO0SM&feature=emb_logo

* https://developers.google.com/web/fundamentals/push-notifications/video

## notes 

### high level summary (based off google docs below)

1 (client) subscribe user to push subscription

2 (server) store subscription data in db

3 (server) make API call to push service (a little unclear whether push service resides on my app server or is a 3rd party service; in which case would you prefer either scenario)

4 (push service) gets the push message data and stores it on its service until

* message target device comes online

* OR message expires

5 browser receives message and dispatches a push event to service worker

### user subscription 

* check browser support (service worker, push api)

* register service worker

* get user permission to sent push messages

* subscribe user to push messages



## google docs (think updated about summer 2019)

* X-(done) https://developers.google.com/web/fundamentals/push-notifications

* X-(done) https://developers.google.com/web/fundamentals/push-notifications/how-push-works

* https://developers.google.com/web/fundamentals/push-notifications/subscribing-a-user

* https://developers.google.com/web/fundamentals/push-notifications/permission-ux

* https://developers.google.com/web/fundamentals/push-notifications/sending-messages-with-web-push-libraries

* https://developers.google.com/web/fundamentals/push-notifications/web-push-protocol

* https://developers.google.com/web/fundamentals/push-notifications/handling-messages

* https://developers.google.com/web/fundamentals/push-notifications/display-a-notification

* https://developers.google.com/web/fundamentals/push-notifications/notification-behaviour

* https://developers.google.com/web/fundamentals/push-notifications/common-notification-patterns

* https://developers.google.com/web/fundamentals/push-notifications/faq

* https://developers.google.com/web/fundamentals/push-notifications/common-issues-and-reporting-bugs