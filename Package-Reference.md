# Package Reference
This page will show you all of the commands in this dependency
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