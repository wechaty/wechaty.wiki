### How to get the permanent id for a contact
You can get the unique ID for a contact/room by contact.id and room.id. However, this id will not keep consistent across Web Sessions.
You can use `contact.alias('uniqueId')` to  set an alias for the contact, and find contact by alias using `Contact.find({alias:uniqueId})`.

Related issues: 
* [#90](https://github.com/wechaty/wechaty/issues/90) 请问可以获取到群号吗？
* [#133](https://github.com/wechaty/wechaty/issues/133) 请问有办法取得个人和群的唯一标识吗？或者有没有办法自己构建

### How to get the permanent id for a room
You cannot do this totally automatically.But you can set the bot's roomAlias in a room, when you want to identify the room, when check room topic, also check the bots' roomAlias in the room using `room.alias('bot')`

Related issues: 
* [#90](https://github.com/wechaty/wechaty/issues/90) 请问可以获取到群号吗？
* [#201](https://github.com/wechaty/wechaty/issues/201) [new feature] set bot's nickname in the group
* [#274](https://github.com/wechaty/wechaty/issues/274) Anyone as a solution to solve problem about cannot get room uniqueId?