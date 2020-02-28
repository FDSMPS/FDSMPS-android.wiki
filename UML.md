Version 2.0 Draft

![](https://github.com/FDSMPS/FDSMPS-android/blob/master/UMLDiagram.png)

Version 1.0 Draft

![](https://github.com/FDSMPS/FDSMPS-android/blob/master/UMLDiagram.png)

https://www.planttext.com/

```
@startuml

title Face Detection System to Monitor Property Security

class Person {
  +String name
  +String phoneNumber
  +String getName()
  +String getPhoneNumber()
}
class User {
  +String username
  +String email
  +String userSettings
  +String notifications
  +String getUsername()
  +String getEmail()
}
class UserSettings {
  +String location
  +List<Person> contactList
  +String Notifications
  +String qrcode
  +String getLocation()
  +List<Person> getContactList()
  +String getQrCode()
}
class Location {
  +String lat
  +String lon
  +String getLat()
  +String getLon()
}
class Notification {
  +Date datetime
  +String notificationId
  +String getDateTime()
  +String getNotificationIdr()
}
class NotificationImages {
  +String notificationId
  +ArrayList<String> images
  +ArrayList<String> getImages()
  +String getNotificationIdr()
}
class SecurityCamera {
  +Date timestamp
  +String qrcode
  +ArrayList<String> curImages
  +Boolean registered
  +String registeredUsername
  +ArrayList<String> getCurImages()
  +Date getTimestamp()
  +Boolean getRegistered()
  +String getQrCode()
  +String getRegisteredUsername()
}

Person <|-down- User
SecurityCamera <|-down- UserSettings

Notification <|-down- NotificationImages
Person "1" *-up- "many" UserSettings
Location "1" *-up- "many" UserSettings
User "1" *-up- "many" Notification

@enduml
```