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

1. if `request?: FriendRequest` is set, then it's a friend request
1. if `request?: FriendRequest` is not set, then it's a friendship confirmation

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
create a bot instance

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
send a `message`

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

get the sender from a message, or set it.

#### 1. Message.from(): Contact

get the sender from a message.

#### 2. Message.from(contact: Contact): void

set a sender to the message

#### 3. Message.from(contactId: string): void

set a sender to the message by contact id

### Message.to(contact?: Contact|string): Contact|void

get the receiver from a message, or set it. 

only deal with Contact, if you need Room, try Message.room()

#### 1. Message.to(): Contact

get the destination of the message

Message.to() will return null if a message is in a room, use Message.room() to get the room.

#### 2. Message.to(contact: Contact): void

set the destination as Contact for the message

#### 3. Message.to(contact: string): void

set the destination as Contact by 'weixin', for the message

### Message.content(content?: string): string

get the content from a message, or set it.

#### 1. Message.content(): string

get the content of the message

#### 2. Message.content(content: string): string

set the content for the message

### Message.room(room?: Room|string): Room|void

get the room from a message, or set it.

#### 1. Message.room(): Room | null

get the room from Message. 

if the message is not in a room, then will return `null`

#### 2. Message.room(room: Room): void

set the room for a Message

#### 3. Message.room(roomId: string): void

set the room by id for a Message

### Message.type(): MsgType

get the type from Message.

some known value of the type list here is:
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

get app type from message, if not apptype, return 0

some known value of the type list here is:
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

get type name from message, list as `Message.type()` shows

### Message.toString(): string

get format content from message, content strip html, Emoji, escape.

### Message.toStringDigest(): string

get format content from message, content example: {typeEx()}[text]

### Message.toStringEx(): string

get format content from message, content example: MediaMessage#counter(getSenderString():getContentString())

### Message.say(content: string): Promise<void>

reply a message to the sender.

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

get the serial number from message

### Message.count(): number

same `as _counter`

### Message.getContentString(): string

get type and content from message, get string like this: {m.type()} + content

### Message.getSenderString(): string

get sender info from message

* if message not in room, get string like this: <name>
* if message in the room, get string like this: <name:topic>

### Message.id: string

get id from message

### Message.readyStream():Promise<NodeJS.ReadableStream>

Call readyStream() to confirm we get all the ReadableStream media data needed. eg: voice, photo, video ...

### Message.filename():string

get filename from media message, if not media message, throw Error
 
### Message.rawObj: string

get rawObj from message, rawObj as follows:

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

print dump info from message, info as follows:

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

print raw dump info from message, info as follows:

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

get name from a contact

### Contact.city(): string | undefined

get region 'city' from a contact

contact should be ready first, or it may get undefine

### Contact.province(): string | undefined

get region 'province' from a contact

contact should be ready first, or it may get undefine

### Contact.gender(): Gender | undefine

get gender from a contact: 

* Unknown = 0,
* Male    = 1,
* Female  = 2,

contact should be ready first, or it may get undefine

### Contact.avatar():

save avatar to file, simple code as follows: (save contact avator to file `${contact.name()}.jpg`)

```
// contact: Contact
const avatarFileName = `${contact.name()}.jpg`
const avatarReadStream = await contact.avatar()
const avatarWriteStream = createWriteStream(avatarFileName)
avatarReadStream.pipe(avatarWriteStream)
```

### Contact.remark(): string | null

get remark name from a contact

### Contact.remark(remark: string): Promise<boolean>

set remark name to a contact

return a Promise<boolean>, true for modify successful, false for failure.

### Contact.weixin(): string | ''

get weixin number from a contact, sometimes cannot get weixin number due to weixin security mechanism, not recommend.

### Contact.star(): boolean

true for star friend, false for no star friend

contact should be ready first, or it may get null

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

true for contact load ready, false for not ready

### Contact.refresh(): Promise<this>

refresh contact data make it ready

### Contact.self(): boolean

true for contact is bot, false for contact not bot

contact should be ready first, or it may get null

### Contact.star(): boolean

true for star contact, false for not star contact

### Contact.stranger(): boolean

true for not friend of bot, false for friend of bot

contact should be ready first, or it may get null

### Contact.say(content: string): Promise<void>

say `content` to Contact

### Contact.toString(): string

return contact.remark || contact.name || contact.id

### Contact.dump()

print contact info on the screen. info as follows:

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

print raw contact info on the screen. info as follows:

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

say `content` inside Room.

if you set `replyTo`, then `say()` will mention them as well.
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

force reload data for Room

### Room Events

`this` is `Sayable` for all listeners.

which means there will be a `this.say()` the method inside listener call, you can use it sending a message to `filehelper`, just for logging/reporting usage for your convenience.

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

find room by topic, if find room more than one, return the first one.

```typescript
Room.find({ topic:"/^ding/i"} ) 
  .then(dingRoom =>{
  //Room Operation
  })
```

### static Room.findAll(query: Query): Promise<Room[]>

find room by topic, return all the match room

### static Room.create(contactList: Contact[], topic?: string): Promise<void>

create a new room.

### Room.add(contact: Contact): Promise<void>

add contact in a room

```typescript
const friend = message.get('from')
const room = Room.find({ name: 'Group Name' })
if (room) {
  room.add(friend)
}
```

### Room.del(contact: Contact): void

delete a contact from room

### Room.topic(): string

get topic from room

### Room.topic(newTopic: string): void

set topic for room 

### Room.nick(contact: Contact): string

get contact's alias in room.

### Room.has(contact Contact): boolean

Check if the room has member `contact`. 

Return `true` if has contact, else return false.

### Room.owner(): Contact|null

get room's owner from room.

not recommand, because cannot always get the owner

### Room.member(name: string): Contact|null

find contact by name in room

### Room.memberList(): Contact[]

get all room member from room

### Room.toString(): string

get room id from room

### Room.toStringEx(): string

get format info from room, info looks like: Room({topic}[id])

### Room.dump()

print room dump info, info list as follows:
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

print room dump raw info, info list as follows:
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

verify message

### FriendRequest.accept(): void

accept a friend request

return a Promise, true for accept successful, false for failure.

### FriendRequest.send(contact: Contact, hello: string): void

send a new friend request

```typescript
const from = message.from()
const request = new FriendRequest()
request.send(from, 'hello~')
```
