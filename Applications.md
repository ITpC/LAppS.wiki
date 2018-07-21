# Basics
  There are two interfaces for LAppS applications (hearafter **services**) are available: Standalone and Reactive. Every service may have several running copies (instances), all working in parallel on the same task.

## Standalone

  Standalone services are not communicating with clients directly. These services are LUA modules those run indefinitely (until shutdown is requested), and doing some jobs that may be required by other services.

  These services are expected to comply with following interface:

  1. Provide methods init() and run() with no arguments.
  2. Call  must_stop() on regular basis to check if LAppS wants to shutdown.

Here is an example service (time_broadcast) which may be found in examples folder of LAppS distribution (broadcasts string with time on CID 0).

```lua
time_broadcast={}
time_broadcast.__index=time_broadcast

time_broadcast["init"]=function()
  bcast:create(1000);
  time_broadcast["nap"]=nap:new();
end

time_broadcast["run"]=function()
  print("running")
  local oon=nljson.decode([[{
      "cid" : 5,
      "message" : [ "" ]
  }]]);
  while not must_stop()
  do
    time_broadcast.nap:usleep(1000000);
    local timenow=os.time();
    local timestr=os.date("%c",timenow);
    oon.message[1]="Server time: "..timestr;
    bcast:send(1000,oon);
  end
end

return time_broadcast;
```
**NOTE**: Standalone services are declared in service descriptors or within lapps.json by setting value of the attribute  **internal** to *true*.

## Reactive services

  Reactive services are responding to clients requests, though NOT limited to request-response schema of communications if using [LAppS protocol](https://github.com/ITpC/LAppS/blob/master/LAppS_Protocol_Specification.md).
  Every reactive service instance will have its own set of clinets. No clients are shared between these services. 

  Reactive services are expected to comply to following interface:
  1. Provide methods **onStart(), onShutdown()** - without arguments
  2.1. For RAW protocol provide method **onMessage(handler,opcode, message)**, Where **handler** is a WebSocket handler - an integer value; **opcode** - WebSocket opcode (an integer value); **message** - lua string value sent by client (may contain binary data with opcode equal 2 - binary). 
  2.2. For LAppS protocol provide method **onMessage(handler,msg_type, message)**. The only difference from above is the msg_type - an integer value from 1 to 4: 
    * - Client Notification
    * - Client Notification with provided **params** attribute not empty
    * - Request
    * - Request with **params** attribute not empty
  3. onDisconnect(handler) - this method will be called when client is disconnected, and its handler will be provided for your service.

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
