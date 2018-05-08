Since 0.6.0 there is a possibility to run standalone Lua applications in LAppS. Main difference with the regular services is that standalone apps are almost decoupled from LAppS and LAppS has very few mechanics to affect their event-loop (or whatever flow they will have).

Standalone apps are still Lua modules with specific interface, and must implement following methods:

  * *init()* - this method will be called before run() and an application have a possibility to initialize any module specific variables and so one
  * *run()* - this method will  be executed by LAppS thread until it finishes. 

Here is a code of demo service *time_broadcast* supplied with LAppS distribution:

```lua

-- Standalone apps are still Lua-modules.
time_broadcast={}
time_broadcast.__index=time_broadcast


-- init method of time_broadcast module, creates a broadcast channel
-- and initialize **nap** object, which is used to sleep later on in code
time_broadcast["init"]=function()
  bcast:create(1000);
  time_broadcast["nap"]=nap:new();
end

-- main method which will run indefinitely, until it decides to stop
time_broadcast["run"]=function()
  -- lets defile our OON broadcast object
  local oon=nljson.decode([[{
      "cid" : 5,
      "message" : [ "" ]
  }]]);

  -- endless loop
  while true
  do
    time_broadcast.nap:usleep(1000000);      -- sleep for 1 second
    local timenow=os.time();                 -- get the os time
    local timestr=os.date("%c",timenow);     -- convert this time into string
    oon.message[1]="Server time: "..timestr; -- assign time string to OON message
    bcast:send(1000,oon);                    -- broadcast the OON message
 
    -- check if we must stop.
    if(must_stop())    
    then
      -- LAppS want to go down, so do we.
      break;
    end
  end
end

return time_broadcast;
```
 

# API

In addition to **bcast** and **nljson** module standalone apps have a special injected global function:

## must_stop()

  * *bool* **must_stop()** - this method returns true if LAppS wants to shutdown or stop the application. It is better to obey the wish of LAppS and do all necessary steps to shutdown the application. Otherwise LAppS will be unable to stop.

## nap

Module nap provides sleep methods for the application

  * **usleep*(*microseconds*) - makes application to wait/sleep for amount of *microseconds*
  * **usleep*(*nanoseconds*) - makes application to wait/sleep for amount of *nanoseconds*
  * **usleep*(*seconds*)  - makes application to wait/sleep for amount of *seconds*

    * *microseconds*, *nanoseconds*, *seconds* - must be a positive (unsigned) integer

