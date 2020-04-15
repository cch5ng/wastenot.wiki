## video

* https://www.youtube.com/watch?time_continue=25&v=_dXBibRO0SM&feature=emb_logo

* https://developers.google.com/web/fundamentals/push-notifications/video

## notes 

### high level summary (based off google docs below)

1 (client) subscribe user to push subscription

2 (server) store subscription data in db

3 (server) make API call to push service (a little unclear whether push service resides on my app server or is a 3rd party service; in which case would you prefer either scenario)

4 (push service) gets the push message data and stores it on its service until


(notes: push service is 3rd party and fixed and specific to each browser; see FAQ from this topic:
https://developers.google.com/web/fundamentals/push-notifications/subscribing-a-user
)

* message target device comes online

* OR message expires

5 browser receives message and dispatches a push event to service worker

### user subscription 

(notes: push api changed so that promises are returned instead of callbacks; need to check what the cur browser support on promises looks like; also if the user expects to get push messages from multiple devices, they need to grant permissions to receive messages separately from each device; desktop vs mobile)


* check browser support (service worker, push api)

* register service worker

* get user permission to sent push messages

* subscribe user to push messages

* send subscription to BE server



## google docs (think updated about summer 2019)

* X-(done) https://developers.google.com/web/fundamentals/push-notifications

* X-(done) https://developers.google.com/web/fundamentals/push-notifications/how-push-works

* X-(done) https://developers.google.com/web/fundamentals/push-notifications/subscribing-a-user

* (TODO) https://developers.google.com/web/fundamentals/push-notifications/permission-ux

* X-(done) https://developers.google.com/web/fundamentals/push-notifications/sending-messages-with-web-push-libraries

* https://developers.google.com/web/fundamentals/push-notifications/web-push-protocol

   * think this is more informational and most of these steps should be abstracted by web-push lib

* X-(done) https://developers.google.com/web/fundamentals/push-notifications/handling-messages

* X-(done) https://developers.google.com/web/fundamentals/push-notifications/display-a-notification

* (TODO) https://developers.google.com/web/fundamentals/push-notifications/notification-behaviour

* https://developers.google.com/web/fundamentals/push-notifications/common-notification-patterns

* https://developers.google.com/web/fundamentals/push-notifications/faq

* https://developers.google.com/web/fundamentals/push-notifications/common-issues-and-reporting-bugs

## resources

* https://github.com/web-push-libs/web-push

* https://caniuse.com/#feat=serviceworkers

* https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerRegistration/getNotifications

## notes

within SW.js file, I can access the service worker using self; self has access to the registration object for the SW