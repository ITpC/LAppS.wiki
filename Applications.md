# Skeleton

Lua Applications running under LAppS are in fact Lua modules which must define several methods:

  * onStart - called once on the application start
  * onShutdown - called once on the application shutdown
  * onMessage - called on every request to application from clients
  * onDisconnect - called if client is disconnected

LAppS supports two protocols for applications to communicate with clients: *raw* and *LAppS* 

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

### nljson module API

  * *nljson* **decode**(*string*) - decodes a *string* into *nljson* object
  * *nljson* **decode_file**(*filename*) - decodes a file, with the given *filename* into *nljson* object
  * *string* **encode**(*nljson*) - encodes an *nljson* userdata object into *string*
  * *string* **to_cbor**(*nljson*) - encodes a given *nljson* object into CBOR vector (lua native string)
  * *nljson* **from_cbor**(*string*) - encodes given cbor vector represented by *string* into *nljson* object
  * *value_type* **find**(*nljson,string*)  - finds a value within *nljson* object  by its key (a *string* value) and returns a value of stored type. This may be a value of an integer,double,string type or the *nljson* object. If no item with given key was found a nil is returned.
  * *void* **traverse**(*nljson,callback*) - traversing through the *nljson* tree and calling a *callback* with 2 arguments for each item, - the key and its value.


## ws

