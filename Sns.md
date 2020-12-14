AWS' Simple Notification Service (SNS) is used to send notifications to the end user and to send emails to the developer from feedback. To send notifications to the user, a Platform Application in SNS is created. This service uses Google Firebase Messaging, so the API key from Firebase is given to SNS. The webservice is responsible for creating Amazon Reference Name (ARNs) that map to a given device token. Whenever a notification needs to be sent, the ARN (which is stored on the user object in the database) is utilized by SNS in order to resolve the correct device to send the notification to. The notification is technically sent by Firebase, SNS is only used in order for the web service to easily determine what user to send the notification to.

The notification format is standard throughout the service and can be found in the [NotificationData model](https://github.com/joshrap67/LiteWeight_WebService/blob/master/src/main/java/models/NotificationData.java) in the code. All notifications are sent as data notifications - that is the notifications don't actually specify a push notification to be displayed. The frontend handles creating the notification according to the action and payload of the data notification sent by this webservice.

The general format of a data notification sent in this service is as follows:

```
{
   "GCM":{
     "data":{
        "default": "default message",
        "metadata": <JSON payload sent by backend according to the notification model>
      }
   }
}
```