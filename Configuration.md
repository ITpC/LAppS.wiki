# Environment Variables

LAppS recognizes following environment variables, if those are not set in environment then the default values are used:
  * LAPPS_HOME - root of LAppS installation (default value: /opt/lapps)
  * LAPPS_CONF_DIR, - directory where the config files reside (default value: /opt/lapps/etc/conf)
  * WS_CONFIG - name of the JSON file with WebSockets Server configuration (default value: ws.json)
  * LAPPS_CONFIG - name of the JSON file with LAppS configuration (default value: lapps.json)

# Configuration files

## ws.json - configuration file for WebSockets Server behavior

```json
{
  "ip" : "0.0.0.0",
  "port" : 5083,
  "workers": {
    "workers" : 3,
    "max_connections" : 1000
  },
  "tls" : true,
  "tls_certificates" : {
     "ca" : "/opt/lapps/etc/ssl/cert.pem",
     "cert" : "/opt/lapps/conf/ssl/cert.pem", 
     "key" : "/opt/lapps/conf/ssl/key.pem"
  },
  "auto_fragment" : true,
  "max_inbound_message_size" : 300000
}
```
  * *listeners* - number of listeners to start.  Must be equal to amount of workers, or makes no sense. will be removed in next release.
  * *ip* - Interface to bind to.
  * *port* - Port to listen on.
  * *workers.workers* - number of IO workers.
  * *workers.max_connections* - max connections per worker, exceeding connections will be declined.
  * *tls* - must be true if LAppS was build with tls support or false otherwise.
  * *tls_certificates.ca* - path to CA certificate provided by LibreSSL
  * *tls_certificates.cert* - path to certificate
  * *tls_certificates.key* - path to key file
  * *auto_fragment* - Enable or disable auto-fragmentation of out messages. Not implemented yet.
  * *max_inbound_message_size* - Limit the size of inbound messages (in bytes). Not implemented yet.

## lapps.json  - LAppS configuration file

```json
{
  "directories" :  {
     "applications" : "apps",
     "app_conf_dir" : "etc",
     "tmp": "tmp",
     "workdir": "workdir"
  },
  "services" : {
     "echo" : {
       "internal" : false,
       "request_target" : "/echo",
       "protocol" : "raw",
       "instances" : 3
     },
     "echo_lapps" : {
       "internal" : false,
       "request_target" : "/echo_lapps",
       "protocol" : "LAppS",
       "instances" : 3       
     }
  }
}
```

