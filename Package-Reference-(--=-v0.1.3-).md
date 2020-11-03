# Package Reference
**(This reference support until v0.1.3)**

This page will show you all of the commands in this dependency

**For Dialogflow user:** You can use the same code to get the data from the request or send the messages to the user. The dependency will automatically detect if you are using Dialogflow or not and get the data from the correct location.
***
### .cat("Your channel access token") or .channelaccesstoken("Your channel access token")
Use this command to tell LINE API Helper your _**channel access token**_.

**Input parameter:**
* Channel Access Token: `string`

**Return:** `Bool true`
> IMPORTANT! You must set your channel access token first before using any command
***
### .channelsecret("Your channel secret")
Use this command to tell LINE API Helper your _**channel secret**_.

**Input parameter:**
* Channel Secret: `string`

**Return:** `Bool true`
> OPTIONAL! LINE API Helper offers you the x-line-signature verification. If you want to verify any request, Please set your channel secret first before calling `.verify()` command

***
### .setrequest("Request object")
Use this command to tell LINE API Helper your _**Request object**_ when the new request has arrived.

**Input parameter:**
* Request Object: `object`

**Return:** `Bool true`
> OPTIONAL! LINE API Helper has the request decode function to help you develop your chatbot easier. But it is optional for you to use my function or handle it by your self.

***
### .reply("replyToken", ["payload"])
When you want to do the reply message back to the user. You can simply use this command.

**Input parameters:**
* replyToken: `string`
* payload: `array`
> Note: Payload is an array of messages' payload in JSON. You can add the messages' payload up to 5 payload

**Return:** `Promise Request`

**Example:**
```
var payload = [
   {
     type: "text",
     text: "Hello from LINE API Helper"
   }
]
lah.reply("Reply Token", payload).then((response) => {
 console.log(response)
}).catch((e) => {
 console.log(e)
})
```

***

### .push("userId", ["payload"])
When you want to do the push message to the user. You can simply use this command.

**Input parameters:**
* userId: `string`
* payload: `array`
> Note: Payload is an array of messages' payload in JSON. You can add the messages' payload up to 5 payload

**Return:** `Promise Request`

**Example:**
```
var payload = [
   {
     type: "text",
     text: "Hello from LINE API Helper"
   }
]
lah.push("userId", payload).then((response) => {
 console.log(response)
}).catch((e) => {
 console.log(e)
})
```

***

### .multicast(["userList"], ["payload"])
When you want to do the push message to some list of the user. You can simply use this command.

**Input parameters:**
* userList: `array`
> Note: userList is an array of userId in string
* payload: `array`
> Note: Payload is an array of messages' payload in JSON. You can add the messages' payload up to 5 payload

**Return:** `Promise Request`

**Example:**
```
var userList = [
  "userId"
]
var payload = [
   {
     type: "text",
     text: "Hello from LINE API Helper"
   }
]
lah.multicast(userList, payload).then((response) => {
 console.log(response)
}).catch((e) => {
 console.log(e)
})
```

***

### .broadcast(["payload"])
When you want to broadcast to all of the users. You can simply use this command.

**Input parameters:**
* payload: `array`
> Note: Payload is an array of messages' payload in JSON. You can add the messages' payload up to 5 payload

**Return:** `Promise Request`

**Example:**
```
var payload = [
   {
     type: "text",
     text: "Hello from LINE API Helper"
   }
]
lah.broadcast(payload).then((response) => {
 console.log(response)
}).catch((e) => {
 console.log(e)
})
```

***

### .verify()
You can easily verify x-line-signature by using this command.
> IMPORTANT! You must set your channel secret by using `.channelsecret("Your channel secret")` before using this command

**Input parameters:**
None

**Return:**

* `Bool true` if this request is a valid request from LINE
* `Bool false` if this request is not a valid request from LINE

***

### .replyToken()
You can easily get the replyToken from the request by using this command.
> IMPORTANT! You must set the request in LINE API Helper by using `.setrequest("Request object")` before using this command

**Input parameters:**
None

**Return:**

* `String replyToken`
* `Bool false` If replyToken is undefined

***

### .userId()
Use this command to easily get the userId from the request
> IMPORTANT! You must set the request in LINE API Helper by using `.setrequest("Request object")` before using this command

**Input parameters:**
None

**Return:**

* `String userId`
* `Bool false` If userId is undefined

***

### .roomId()
Use this command to easily get the roomId from the request
> IMPORTANT! You must set the request in LINE API Helper by using `.setrequest("Request object")` before using this command

**Input parameters:**
None

**Return:**

* `String roomId`
* `Bool false` If roomId is undefined

***

### .groupId()
Use this command to easily get the groupId from the request
> IMPORTANT! You must set the request in LINE API Helper by using `.setrequest("Request object")` before using this command

**Input parameters:**
None

**Return:**

* `String groupId`
* `Bool false` If groupId is undefined

***

### .sourcetype()
Use this command to easily get the source.type from the request
> IMPORTANT! You must set the request in LINE API Helper by using `.setrequest("Request object")` before using this command

**Input parameters:**
None

**Return:**

* `String source.type`
* `Bool false` If source.type is undefined

***

### .eventtype()
Use this command to easily get the event type from the request
> IMPORTANT! You must set the request in LINE API Helper by using `.setrequest("Request object")` before using this command

**Input parameters:**
None

**Return:**

* `String events[0].type`
* `Bool false` If events[0].type is undefined

> Note: In LINE Messaging API. It has 13 webhook event types. See also in ([this document](https://medium.com/linedevth/12-%E0%B8%AA%E0%B8%B1%E0%B8%8D%E0%B8%8D%E0%B8%B2%E0%B8%93%E0%B8%88%E0%B8%B2%E0%B8%81-webhook-events-%E0%B8%97%E0%B8%B5%E0%B9%88%E0%B8%88%E0%B8%B0%E0%B8%9B%E0%B8%A5%E0%B8%B8%E0%B8%81%E0%B9%83%E0%B8%AB%E0%B9%89-line-bot-%E0%B8%82%E0%B8%AD%E0%B8%87%E0%B8%84%E0%B8%B8%E0%B8%93%E0%B8%95%E0%B8%B7%E0%B9%88%E0%B8%99%E0%B8%88%E0%B8%B2%E0%B8%81%E0%B8%A0%E0%B8%A7%E0%B8%B1%E0%B8%87%E0%B8%84%E0%B9%8C-4cb7da653274)) to view all of them

***

### .message()
Use this command to easily get the message object from the request
> IMPORTANT! You must set the request in LINE API Helper by using `.setrequest("Request object")` before using this command

**Input parameters:**
None

**Return:**

* `JSON events[0].message`
* `Bool false` If events[0].message is undefined

*** 

### .getcontent("messageId")
Use this command to get the content from these message type in binary

* image, video, audio, file
> IMPORTANT! You must set the request in LINE API Helper by using `.setrequest("Request object")` before using this command

**Input parameters:**

* `String messageId`

**Return:**

* `Promise Request`

*** 




