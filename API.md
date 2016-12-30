I'll try my best to keep the API as simple as it can be.

# Event

Wechaty supports the following events:

1. scan
2. login
3. logout
4. message
5. error
6. friend
7. room-join
8. room-leave
9. room-topic

### 1. Event: `scan`

A `scan` event will be emitted when the bot needs to show you a QR Code for scanning.

```typescript
wechaty.on('scan', (this: Sayable, url: string, code: number) => {
  console.log(`[${code}] Scan ${url} to login.` )
})
```

1. URL: {String} the QR code image URL
2. code: {Number} the scan status code. some known status of the code list here is:
    1. 0    initial
    1. 200  login confirmed
    1. 201  scaned, wait for confirm
    1. 408  waits for scan

`scan` event will be emitted when it will detect a new code status change.

### 2. Event: `login`

After the bot login full successful, the event `login` will be emitted, with a [Contact](#class-contact) of current logined user.
```typescript
wechaty.on('login', (this: Sayable, user: Contact) => {
  console.log(`user ${user} login`)
})
```

### 3. Event: `logout`

`logout` will be emitted when bot detected log out, with a [Contact](#class-contact) of the current login user.

```typescript
wechaty.on('logout', (this: Sayable, user: Contact) => {
  console.log(`user ${user} logout`)
})
```

### 4. Event: `message`

Emit when there's a new message.

```typescript
wechaty.on('message', (this: Sayable, message: Message) => {
  console.log('message ${message} received')
})
```

### 5. Event: `error`

Emit when there's an error occurred.

```typescript
wechaty.on('error', (this: Sayable, err: Error) => {
  console.log('error ${err.message} received')
})
```
The `message` here is a [Message](#class-message).


### 6. Event: `friend`

`friend` event will be fired when we got a new friend request, or friendship is confirmed.

1. If `request?: FriendRequest` is set, then it's a friend request
1. If `request?: FriendRequest` is not set, then it's a friendship confirmation

```ts
wechaty.on('friend', (this: Sayable, contact: Contact, request?: FriendRequest) => {
  if (request) {  // 1. request to be friend from new contact
    request.accept()
    console.log('auto accepted for ' + contact + ' with message: ' + request.hello)
  } else {        // 2. confirm friend ship
    console.log('new friend ship confirmed with ' + contact))
  }
})
```

### 7. Event: `room-join`

```ts
wechaty.on('room-join', (this: Sayable, room: Room, inviteeList: Contact[], inviter: Contact) => {
  const nameList = inviteeList.map(c => c.name()).join(',')
  console.log(`Room ${room.topic()} got new member ${nameList}, invited by ${inviter}`)
})
```

### 8. Event: `room-leave`

```typescript
wechaty.on('room-leave', (this: Sayable, room: Room, leaverList: Contact[]) => {
  const nameList = leaverList.map(c => c.name()).join(',')
  console.log(`Room ${room.topic()} lost member ${nameList}`)
})
```

### 9. Event: `room-topic`

```typescript
wechaty.on('room-topic', (this: Sayable, room: Room, topic: string, oldTopic: string, changer: Contact) => {
  console.log(`Room ${room.topic()} topic changed from ${oldTopic} to ${topic} by ${changer.name()}`)
})
```

## Wechaty Class
Main bot class.

### Wechaty.instance(profile:string): Wechaty
Create a bot instance

```typescript
const bot = Wechaty.instance({
  profile: 'my-bot'
})
```

1. `profile`(OPTIONAL): profile name. if a profile name is provided, wechaty will save login status to it, and automatically restored on next time of wechaty start(restart).
    * can be set by environment variable: `WECHATY_PROFILE`
1. ~~`token`(OPTIONAL): wechaty io token. Be used to connect to cloud bot manager.~~

### Wechaty.init(): Wechaty
Initialize the bot, return Promise.

```typescript
wechaty.init()
.then(() => {
  // do other stuff with bot here
}
```

### Wechaty.send(message: Message): Wechaty
Send a `message`

```typescript
const msg = new Message()
msg.to('filehelper')
msg.content('hello')

wechaty.send(msg)
```

### Wechaty.say(content: string)

`Wechaty` is `Sayable`, this method will send message to `filehelper`, just for logging/reporting usage for your convenience


```typescript
wechaty.say('hello')
```


## Message Class

All wechat messages will be encapsulated as a Message.

`Message` is `Sayable`

### Message.from(contact?: Contact|string): Contact

Get the sender from a message, or set it.

#### 1. Message.from(): Contact

Get the sender from a message.

#### 2. Message.from(contact: Contact): void

Set a sender to the message

#### 3. Message.from(contactId: string): void

Set a sender to the message by contact id

### Message.to(contact?: Contact|string): Contact|void

Get the receiver from a message, or set it. 

Only deal with Contact, if you need Room, try Message.room()

#### 1. Message.to(): Contact

Get the destination of the message

Message.to() will return null if a message is in a room, use Message.room() to get the room.

#### 2. Message.to(contact: Contact): void

Set the destination as Contact for the message

#### 3. Message.to(contact: string): void

Set the destination as Contact by 'weixin', for the message

### Message.content(content?: string): string

Get the content from a message, or set it.

#### 1. Message.content(): string

Get the content of the message

#### 2. Message.content(content: string): string

Set the content for the message

### Message.room(room?: Room|string): Room|void

Get the room from a message, or set it.

#### 1. Message.room(): Room | null

Get the room from the message. 

If the message is not in a room, then will return `null`

#### 2. Message.room(room: Room): void

Set the room for a message

#### 3. Message.room(roomId: string): void

Set the room by id for a message

### Message.type(): MsgType

Get the type from the message.

Some known value of the type list here is:
* TEXT               1  
* IMAGE              3     
* VOICE              34    
* VERIFYMSG          37
* POSSIBLEFRIEND_MSG 40
* SHARECARD          42
* VIDEO              43
* EMOTICON           47
* LOCATION           48
* APP                49
* VOIPMSG            50
* STATUSNOTIFY       51
* VOIPNOTIFY         52
* VOIPINVITE         53
* MICROVIDEO         62    
* APP                49   
* SYSNOTICE          9999 
* SYS                10000 
* RECALLED           10002

### Message.typeApp(): AppMsgType

Get the app type from message, if not apptype, return 0

Some known value of the type list here is:
* TEXT                      1
* IMG                       2
* AUDIO                     3
* VIDEO                     4
* URL                       5
* ATTACH                    6
* OPEN                      7
* EMOJI                     8
* VOICE_REMIND              9
* SCAN_GOOD                 10
* GOOD                      13
* EMOTION                   15
* CARD_TICKET               16
* REALTIME_SHARE_LOCATION   17
* TRANSFERS                 2e3
* RED_ENVELOPES             2001
* READER_TYPE               100001

### Message.typeEx(): string | number

Get the type name from a message, list as `Message.type()` shows

### Message.toString(): string

Get the format content from a message, content strip html, Emoji, escape.

### Message.toStringDigest(): string

Get the format content from a message, content example: {typeEx()}[text]

### Message.toStringEx(): string

Get the format content from a message, content example: MediaMessage#counter(getSenderString():getContentString())

### Message.say(content: string): Promise<void>

Reply a message to the sender.

### Message.ready(): Promise<Message>

A message may be not fully initialized yet. Call `ready()` to confirm we get all the data needed.

Return a Promise, will be resolved when all message data is ready.

```typescript
message.ready()
.then(() => {
  // Here we can be sure all the data is ready for use.
})
```

### Message.self(message: Message): boolean

Check if a message is sent by self.

Return `true` for send from self, `false` for send from others.

```typescript
if (message.self()) {
  console.log('this message is sent by myself!')
}
```

### Message._counter: number

Fet the serial number from a message

### Message.count(): number

Same `as _counter`

### Message.getContentString(): string

Get the format content from a message, format content example: {m.type()} + content

### Message.getSenderString(): string

Get the sender from a message

* If the message not in a room, sender example : <name>
* If the message in a room, sender example: <name:topic>

### Message.id: string

Get the id from a message

### Message.readyStream():Promise<NodeJS.ReadableStream>

Call readyStream() to confirm we get all the ReadableStream media data needed. eg: voice, photo, video ...

### Message.filename():string

Get the filename from a media message, if not media message, throw Error
 
### Message.rawObj: string

Get the rawObj from a message, rawObj as follows:

```
{ MsgId: 
  FromUserName: 
  ToUserName: 
  MsgType: 
  Content: 
  Status: 
  ImgStatus: 
  CreateTime:
  VoiceLength: 
  PlayLength: 
  FileName: 
  FileSize: 
  MediaId: 
  Url: 
  AppMsgType: 
  StatusNotifyCode: 
  StatusNotifyUserName: 
  RecommendInfo:
   { UserName: 
     NickName: 
     QQNum: 
     Province: 
     City: 
     Content: 
     Signature: 
     Alias: 
     Scene: 
     VerifyFlag: 
     AttrStatus: 
     Sex: 
     Ticket: 
     OpCode:  },
  ForwardFlag: 
  AppInfo: { AppID: , Type:  },
  HasProductId: 
  Ticket: 
  ImgHeight: 
  ImgWidth: 
  SubMsgType: 
  NewMsgId: 
  OriContent: 
  MMPeerUserName: 
  MMDigest: 
  MMIsSend: 
  MMIsChatRoom:
  LocalID: 
  ClientMsgId: 
  MMActualContent: 
  MMActualSender: 
  MMDigestTime: 
  MMDisplayTime:
  MMTime:  }
```

### Message.dump()

Print dump info from a message, info as follows:

```
======= dump message =======
id:
type: 
from: 
to: 
content:
status: 
digest:
date:
url:
```

### Message.dumpRaw()

Print raw dump info from a message, info as follows:

```
MsgId:
FromUserName: 
ToUserName: 
MsgType: 
Content: 
Status: 
ImgStatus: 
CreateTime:
VoiceLength: 
PlayLength: 
FileName:
FileSize:
MediaId:
Url:
AppMsgType: 
StatusNotifyCode: 
StatusNotifyUserName:
RecommendInfo: 
ForwardFlag: 
AppInfo: 
HasProductId: 
Ticket:
ImgHeight: 
ImgWidth: 
SubMsgType: 
NewMsgId:
OriContent:
MMPeerUserName: 
MMDigest: 
MMIsSend:
MMIsChatRoom:
LocalID:
ClientMsgId:
MMActualContent:
MMActualSender: 
MMDigestTime: 
MMDisplayTime:
MMTime: 
```

## Contact Class

`Contact` is `Sayable`

### Contact.id: string

Uniq id

### Contact.name(): string | '' 

Get the name from a contact

### Contact.city(): string | undefined

Get the region 'city' from a contact

Contact should be ready first, or it may get undefine

### Contact.province(): string | undefined

Get the region 'province' from a contact

Contact should be ready first, or it may get undefine

### Contact.gender(): Gender | undefine

Get the gender from a contact: 

* Unknown = 0,
* Male    = 1,
* Female  = 2,

Contact should be ready first, or it may get undefine

### Contact.avatar():

Save avatar to file, simple code as follows: (save contact avator to file `${contact.name()}.jpg`)

```
// contact: Contact
const avatarFileName = `${contact.name()}.jpg`
const avatarReadStream = await contact.avatar()
const avatarWriteStream = createWriteStream(avatarFileName)
avatarReadStream.pipe(avatarWriteStream)
```

### Contact.remark(): string | null

Get the remark name from a contact

### Contact.remark(remark: string): Promise<boolean>

Set remark name to a contact

Return a Promise<boolean>, true for modify successful, false for failure.

### Contact.weixin(): string | ''

Get the weixin number from a contact, 

Sometimes cannot get weixin number due to weixin security mechanism, not recommend.

### Contact.star(): boolean

Check it the contact is star contact.

True for star friend, False for no star friend

Contact should be ready first, or it may get null

### Contact.ready(): Promise<Contact>

A Contact may be not fully initialized yet. Call `ready()` to confirm we get all the data needed.

Return a Promise, will be resolved when all data is ready.

```typescript
contact.ready()
        .then(() => {
          // Here we can be sure all the data is ready for use.
        })
```

### Contact.isReady(): boolean

Check if contact is fully initialized.

True for contact initialized successfuly, False for not initialized yet

### Contact.refresh(): Promise<this>

Force reload data for Contact

### Contact.self(): boolean

Check if contact is self

True for contact is self, False for contact is others

Contact should be ready first, or it may get null

### Contact.stranger(): boolean

Check if contact is strange

True for not friend of the bot, False for friend of the bot

Contact should be ready first, or it may get null

### Contact.say(content: string): Promise<void>

Say `content` to Contact

### Contact.toString(): string

Return contact.remark || contact.name || contact.id

### Contact.dump()

Print contact info on the screen. info as follows:

```
======= dump contact =======
id: 
uin: 
weixin:
name:
remark:
sex: 
province:
city:
signature:
address:
star:
stranger:
avatar: 
```

### Contact.dumpRaw()

Print raw contact info on the screen. info as follows:

```
======= dump raw contact =======
Alias:
AppAccountFlag: 
AttrStatus:
ChatRoomId: 
City:
ContactFlag:
DisplayName:
EncryChatRoomId: 
HeadImgUrl: 
HideInputBarFlag: 
KeyWord:
MMFromBatchGet:
MMFromBatchget:
MMOrderSymbol:
MemberCount: 
MemberList:
NickName:
OwnerUin: 
PYInitial:
PYQuanPin:
Province:
RemarkName:
RemarkPYInitial:
RemarkPYQuanPin:
Sex: 
Signature:
SnsFlag: 
StarFriend: 
Statues: 
Uin: 
UniFriend: 
UserName: 
VerifyFlag: 
_h: 50
_index:
_offsetTop:
stranger:
```

## Class Room

`Room` is `Sayable`

Doc is cheap, show you code: [Example/Room-Bot](https://github.com/wechaty/wechaty/blob/master/example/room-bot.ts)

### Room.say(content: string, replyTo: Contact|Contact[]): Promise<void>

Say `content` inside Room.

If you set `replyTo`, then `say()` will mention them as well.
> "@replyTo content"

### Room.ready(): Promise<Room>
A room may be not fully initialized yet. Call `ready()` to confirm we get all the data needed.

Return a Promise, will be resolved when all data is ready.

```typescript
room.ready()
    .then(() => {
      // Here we can be sure all the data is ready for use.
    })
```

### Room.refresh(): Promise<Room>

Force reload data for Room

### Room Events

`this` is `Sayable` for all listeners.

Which means there will be a `this.say()` the method inside listener call, you can use it sending a message to `filehelper`, just for logging/reporting usage for your convenience.

#### Event: `join`

```typescript
Room.on('join', (this: Room, inviteeList: Contact[], inviter: Contact) => void)
```

Event `join`: Room New Member

```typescript
room.on('join', function(inviteeList, inviter) {
  console.log(`the room ${room.topic()}, got new members invited by ${inviter.name()}`)
})
```

#### Event: `leave`

```typescript
Room.on('leave', (this: Room, leaverList: Contact[]) => void)
```

#### Event: `topic`

```typescript
Room.on('topic', (this: Room, topic: string, oldTopic: string, changer: Contact) => void)
```

### Query Type

```typescript
type Query = { topic: string|Regex }
Room.find(query : Query) : Room | null
Room.findAll(query : Query) : Room[]
```

### static Room.find(query: Query): Promise<Room>

Find room by topic, if the result more than one, return the first one.

```typescript
Room.find({ topic:"/^ding/i"} ) 
  .then(dingRoom =>{
  //Room Operation
  })
```

### static Room.findAll(query: Query): Promise<Room[]>

Find room by topic, return all the match room

### static Room.create(contactList: Contact[], topic?: string): Promise<void>

Create a new room.

### Room.add(contact: Contact): Promise<void>

Add contact in a room

```typescript
const friend = message.get('from')
const room = Room.find({ name: 'Group Name' })
if (room) {
  room.add(friend)
}
```

### Room.del(contact: Contact): void

Delete a contact from the room

### Room.topic(): string

Get topic from the room

### Room.topic(newTopic: string): void

Set topic for the room 

### Room.nick(contact: Contact): string

Get the contact's alias in room.

### Room.has(contact Contact): boolean

Check if the room has member `contact`. 

Return `true` if has contact, else return `false`.

### Room.owner(): Contact|null

Get room's owner from the room.

Not recommand, because cannot always get the owner

### Room.member(name: string): Contact|null

Find the contact by name in room

### Room.memberList(): Contact[]

Get all room member from the room

### Room.toString(): string

Get room id from the room

### Room.toStringEx(): string

Get format info from the room, info example: Room({topic}[id])

### Room.dump()

Print room dump info, info list as follows:
```
======= dump Room =======
id: 
encryId: 
topic:
ownerUin: 
memberList: 
nickMap: 
```

### Room.dumpRaw()

Print room dump raw info, info list as follows:
```
======= dump raw Room =======
Alias:
AppAccountFlag: 
AttrStatus: 
ChatRoomId:
ChatRoomOwner: 
City:
ContactFlag: 
DisplayName:
EncryChatRoomId: 
HeadImgUpdateFlag: 
HeadImgUrl: 
seq=0&username=@@fbe96823ec4c12f6dce7786dd6156aa78bb9270b98ddedc8bfbcf0df7c832db4&skey=
HideInputBarFlag: 
KeyWord:
MMFromBatchGet:
MMFromBatchget:
MMInChatroom:
MMOrderSymbol:
MemberCount: 
MemberList:
NickName:
OwnerUin: 
PYInitial:
PYQuanPin:
Province:
RemarkName:
RemarkPYInitial:
RemarkPYQuanPin:
Sex: 
Signature:
SnsFlag: 
StarFriend: 
Statues: 
Uin: 
UniFriend: 
UserName: 
VerifyFlag: 
stranger:
```

## Class FriendRequest

Send, receive friend request, and friend confirmation events.

When someone sends you a friend request, there will be a Wechaty `friend` event fired.

```typescript
wechaty.on('friend', (contact: Contact, request: FriendRequest) => {
  if (request) {  // 1. request to be friend from new contact
    request.accept()
    console.log('auto accepted for ' + contact + ' with message: ' + request.hello)
  } else {        // 2. confirm friend ship
    console.log('new friend ship confirmed with ' + contact))
  }
})
```

Doc is cheap, read code: [Example/Friend-Bot](https://github.com/wechaty/wechaty/blob/master/example/friend-bot.ts)

### FriendRequest.hello: string

Verify message

### FriendRequest.accept(): void

Accept a friend request

Return a Promise, true for accept successful, false for failure.

### FriendRequest.send(contact: Contact, hello: string): void

Send a new friend request

```typescript
const from = message.from()
const request = new FriendRequest()
request.send(from, 'hello~')
```
