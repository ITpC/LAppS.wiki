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

An msg_type parameter is a helper parameter that provides information on type of the request over LAppS protocol. myg_type is an integer with values from 1 to 4:

1. Client Notification
2. Client Notification with *params* attribute
3. Request
4. Request with *params* attribute

# API

