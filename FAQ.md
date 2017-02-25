### How to get unique ID for a contact
*  Keyword:
`weixinId`    `contactId`   `uniqueId` `contact`

* Solution
Just using `contact.alias('uniqueId')` to  set an alias for the contact, and find contact by alias using `Contact.find({alias:uniqueId})` can solve the issue.

* [Click to get more information](https://github.com/wechaty/wechaty/issues/133 "Click to get more information")