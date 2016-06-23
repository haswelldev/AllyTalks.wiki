##### Requests:

###### Auth:

* path: `/api/auth`
* method: `post`
* data: 
```
login : string
password : string
```
* returns `token: string` or [JsonException](https://github.com/421p/AllyTalks/wiki/JsonException)

_token is used to recognize client. new token on each login_

***

###### Register:

* path: `/api/register`
* method: `post`
* data: 
```
login : string
password : string
email : string
nickname : string
```
* returns `token: string` if success or [JsonException](https://github.com/421p/AllyTalks/wiki/JsonException)

***

##### Messages:
_all messages should be sent dirrectly to the websocket server, `ws://127.0.0.1:7777` in vagrant box_

##### Service messages:

Client may send some messages to the serivce (means _server_) and receive messages on errors or non human-to-human events.

***

###### Error message [server->client] :

```
{
    "type":"error",
    "receiver":"service",
    "message" : "something goes wrong"
}
```

Used as response for all errors.

***

###### Auth [client -> server]:

```
{
    "type":"auth",
    "receiver":"service",
    "token" : "your_token"
}
```
Used for adding client to `OnlineClientsCollection` ( just sets you online )
Responses as **ErrorMessage** or

###### Auth [server -> client]:

```
{
    "type":"auth",
    "sender":"service",
    "message" : "success"
}
```

***

##### Regular messager:

###### Message [client -> server]:

```
{
    "type":"message",
    "receiver":"that_guy_you_may_know",
    "message" : "hello friend",
    "token" : "your_token"
}
```

Responses with **ErrorMessage** or no response.

`that_guy_you_may_know` will receive it as:

###### Message [client -> server]:

```
{
    "type":"message",
    "sender":"that_guy_you_may_know",
    "message" : "hello friend"
}
```


