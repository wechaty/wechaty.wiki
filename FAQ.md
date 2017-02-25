### How to get the permanent id for a contact
You can get the unique ID for a contact/room by contact.id and room.id. However, this id will not keep consistent across Web Sessions.
You can use `contact.alias('uniqueId')` to  set an alias for the contact, and find contact by alias using `Contact.find({alias:uniqueId})` can solve the issue.

[Click to get more information](https://github.com/wechaty/wechaty/issues/133 "Click to get more information")