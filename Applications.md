# Basics
  Right now there is only one interface for LAppS applications available: the applications reacting on clients requests. There are two protocols available for these applications: raw and [LAppS protocol](https://github.com/ITpC/LAppS/blob/master/LAppS_Protocol_Specification.md). Every LAppS application may run several copies of itself (instances). Every instance will have its own set of clients connected. There are no data shared between instances. These instances serve only as a scaleability measure, insuring that there is enough computing power provided to serve the clients requests.

# Skeleton

Lua Applications running under LAppS are in fact Lua modules which must define several methods:

  * **onStart** - called once on the application start. May never block indefinitely because the application will never start working otherwise.
  * **onShutdown** - called once on the application shutdown. May never block indefinitely, because the application will never shutdown so the LAppS will never shutdown too.
  * **onMessage** - called on every request to application from clients. This method must block until response is send (if the response is required), otherwise next message will be queued.
  * **onDisconnect** - called if client is disconnected. May never block indefinitely.

LAppS supports two protocols for applications to communicate with clients: *raw* and *LAppS*. The key difference between two protocols is reflected in *onMessage* arguments. 

Both variants receive connection handler as a first argument, which must be used to respond later on.

For the raw protocol the raw message received from client is passed as the third argument. As a second argument the message opcode is passed. 

For the LAppS protocol, the client's message is validated to comply with LAppS protocol specification and if the validation successful the message passed as a third argument as an nljson object. The second argument represents the message type (see bellow)

The minimal application skeleton looks like this (onMessage method is specific to *raw* protocol in this example):


```lua
myapp = {}
  
myapp.__index = myapp;

myapp["onStart"]=function()
  -- do something on start
end

myapp["onDisconnect"]=function(handler)
  -- handler - is a unique client identifier
  -- react on client disconnect
end

myapp["onShutdown"]=function()
  -- do something on shutdown
end

myapp["onMessage"]=function(handler,opcode, message)
  -- it is an echo, - we return back the same message 
  local result, errmsg=ws:send(handler,opcode,message);
  if(not result)
  then
    print("myapp::OnMessage(): "..errmsg);
  end
  return result;
end

return myapp;
```

The method *onMessage* for *LAppS* protocol (as defined in LAppS protocol specification 1.0) receives different parameters:

```lua
myapp["onMessage"]=function(handler,msg_type, message)
end
```

An *msg_type* parameter is a helper parameter that provides information on type of the request over LAppS protocol. *myg_type* is an integer with values from 1 to 4:

1. Client Notification
2. Client Notification with *params* attribute
3. Request
4. Request with *params* attribute


A *message* is an **nljson** userdata object.

# API

There are two pre-loaded modules: *nljson*, *ws*.  You do not have to load them in your application. Even more you can't load them, while they are not exists as a modules.

## nljson

nljson - is a module for encoding/decoding JSON objects to/from string representation. It does not decode JSON-strings into native Lua tables, instead it decodes it into userdata objects of nljson type. It is capable to encode Lua tables into nljson objects. The nljson objects can be easily and very efficiently converted to/from CBOR vectors. It acts as a replacement for Lua native tables giving the Lua applications a possibility to overcome 1GB memory limit.

### functions

  * *nljson* **decode**(*string*) - decodes a *string* into *nljson* object
  * *nljson* **decode_file**(*filename*) - decodes a file, with the given *filename* into *nljson* object
  * *string* **encode**(*nljson*) - encodes an *nljson* userdata object into *string*
  * *string* **to_cbor**(*nljson*) - encodes a given *nljson* object into CBOR vector (lua native string)
  * *nljson* **from_cbor**(*string*) - encodes given cbor vector represented by *string* into *nljson* object
  * *value_type* **find**(*nljson,string*)  - finds a value within *nljson* object  by its key (a *string* value) and returns a value of stored type. This may be a value of an integer,double,string type or the *nljson* object. If no item with given key was found a nil is returned.
  * *void* **traverse**(*nljson,callback*) - traversing through the *nljson* tree and calling a *callback* with 2 arguments for each item, - the key and its value.
  * *string* **encode_pretty**(*nljson,[indent]*) - encode native nljson object as a JSON-string with optional indentation (default 2)
  * *boolean* **empty**(*nljson*) - returns true if provided nljson object/array is empty, false otherwise.
  * *string* **typename**(*nljson*) - returns name of the type for given nljson object. Returned values are: "null", "boolean","string","number","object","array".


## ws

The **ws** pre-loaded module has only two methods: *send* and *close*. The interface of the methods depends on type of the protocol an application uses.

  * *Interface for raw protocol*
    * *boolean*,[*string*] **send**(*handler*,*opcode*,*string*) - on success only *true* is returned, on fail the *false* and the error message are returned. 
      * *handler* - integer value received as an argument of onMessage method of your application.
      * *opcode* -  WebSocket's opcode. The valid *opcode*-s are the 1 (TEXT) and 2 (BINARY). Any other opcodes will result in a failure as result of the call to this method.
      * *string* - is the message you would like to send to the client. NOTE: Lua strings are capable of containing binary data. 
    * *boolean*,[*string*] **close**(*handler*, *close_code*[,*string*]) - on success only *true* is returned, on fail the *false* and the error message are returned
      * *handler* - integer value received as an argument of onMessage method of your application.
      * *close_code* - a valid WebSocket's close code as defined in RFC 6455.
      * *string* - is an optional error message for close frame. 
  * *Interface for LAppS protocol*
    * *boolean*,[*string*] **send**(*handler*,*nljson*) - on success only *true* is returned, on fail the *false* and the error message are returned. 
      * *handler* - integer value received as an argument of onMessage method of your application.
      * *nljson* - an nljson object with the message as defined in LAppS protocol specification 1.0. This method validates the message you would like to send. Invalid messages will result in error upon execution of this method. The application might be shutdown for the reason of violating LAppS protocol.
    * *boolean*,[*string*] **close**(*handler*, *close_code*[,*string*]) - on success only *true* is returned, on fail the *false* and the error message are returned. This method behaves exactly the same for LAppS protocol as for raw protocol.

## bcast

The **bcast** pre-loaded module is available only for LAppS protocol. This module serves a purpose of broadcasting messages to clients.

  * *boolean*[,*string*] **create**(*channel_id*) - create channel with provided channel id. On success returns *true*. If channel already exists, then this method returns false. Optionally a string with error message is returned, whenever the usage of this method is incorrect.
  * *boolean*[,*string*] **subscribe**(*channel_id*, *handler*) - subscribes a client specified by IO-handler, to specified broadcast channel. Returns *true* on success. Returns false if channel does not exists. Optionally returns error message, if the usage of this method is incorrect.
  * *boolean*[,*string*] **unsubscribe**(*channel_id*, *handler*) - unsubscribes a client specified by IO-handler, from specified broadcast channel. Returns *true* on success. Returns false if channel does not exists. Optionally returns error message, if the usage of this method is incorrect.
  * *boolean*[,*string*] **send**(*channel_id*, message) - queues a broadcast message to specified channel. The `message' must be an nljson OON object. Sending to CCH is forbidden. Returns true if message is a valid OON object, with cid not equal 0 and the channel is exists, otherwise returns false. Optionally  returns an error message on incorrect usage of this method.
