# An example of the application using LAppS protocol

## Configuration
### lapps.json
  In services section we add the service descriptor:
```json
    "echo_lapps" : {
       "internal" : false,
       "request_target" : "/echo_lapps",
       "protocol" : "LAppS",
       "instances" : 3       
     }
```
  This descriptor defines the protocol we intend to use (LAppS), number of parallel instances of this application, and the request target (/echo_lapps).

### Directory structure

Separate folder is not required though it makes better overview of the application content, when all the files of the application are under same root. The name of the application will be added to the search path on LAppS start (/opt/lapps/apps/echo_lapps/?.lua)


```bash
 mkdir /opt/lapps/apps/echo_lapps
```

### Main module

The name of the module-file must be exactly the same as the name of service plus '.lua' extension. In our case it is echo_lapps.lua

```lua
--[[ echo_lapps.lua module]] --

-- definition of the module table

echo_lapps = {}
echo_lapps.__index = echo_lapps;


-- lets separate the application into several files, and then import them into main module.

maps=require("lapps_echo_maps"); -- some global objects
local methods=require("lapps_echo_methods"); -- implementation of the methods

-- two obligatory methods we will not use in this application, though we must define them
echo_lapps["onStart"]=function()
end

echo_lapps["onShutdown"]=function()
end


-- lets define method for handling incorrect remote calls to non-existing methods
echo_lapps["method_not_found"] = function(handler)
-- prepare the message
  local err_msg=nljson.decode([[{
    "status" : 0,
    "error" : {
      "code" : -32601,
      "message": "No such method"
    },
    "cid" : 0
  }]]);

-- send the message
  ws:send(handler,err_msg);

-- close the socket.
  ws:close(handler,1003); -- WebSocket close code here. 1003 - "no comprende", 
                          -- lets close clients which asking for wrong methods
end

-- now lets define the onMessage handler
--[[
--  @param handler - io handler to use for ws:send and ws:close
--  @param msg_type - helper enum defining type of the message received:
--    1 - Client Notification Message
--    2 - Client Notification Message with params attribute
--    3 - Request
--    4 - Request with params attribute
--  @param message - an nljson userdata object
--]]
echo_lapps["onMessage"]=function(handler,msg_type, message)
  -- lets define basic skeleton of reactions to different kind of requests we receive:
  local switch={
    [1] = function() -- a CN message does not require any response. Let's restrict CN's without params
            -- NOTE: all error messages for requests are delivered to CCH (cid:0)
            local err_msg=nljson.decode([[{
              "status" : 0,
              "error" : {
                "code" : -32600,
                "message": "This server does not accept Client Notifications without params"
              },
              "cid" : 0 
            }]]);
            ws:send(handler,err_msg);
            ws:close(handler,1003); -- WebSocket close code here. 1003 - "no comprende"
          end,
    [2] = function() -- a CN with params,  does not require any response.
            local method=methods._cn_w_params_method[message.method] or echo.method_not_found;
            method(handler,message.params);
          end,
    [3] = function() -- requests without params are unsupported by this app
            local method=echo.method_not_found;
            method(handler);
          end,
    [4] = function()
            local method=methods._request_w_params_method[message.method] or echo.method_not_found;
            method(handler,message.params);
          end
  }

  -- execute
  switch[msg_type]();

  -- onMessage must return boolean value. if you return false here, the socket will be closed by application server.
  return true;
end

-- return table
return echo_lapps;
```