_config.json_ acts as the main configuration file and is stored in _/pathtogenieacs/config/_. In this path there's also a backup file of the main config (_config-sample.json_).

<pre>
{
  "DATABASE_NAME" : "genieacs",
  "MONGODB_SOCKET" : "/tmp/mongodb-27017.sock",
  "REDIS_SOCKET" : "6379",
  "ACS_INTERFACE" : "0.0.0.0",
  "ACS_PORT" : 7547,
  "ACS_HTTPS_INTERFACE" : "0.0.0.0",
  "ACS_HTTPS_PORT" : 7548,
  "API_INTERFACE" : "0.0.0.0",
  "API_PORT" : 7557,
  "FILES_INTERFACE" : "0.0.0.0",
  "FILES_PORT" : 7567,
  "FILES_IP" : "192.168.0.1",
  "LOG_INFORMS" : true,
  "DEBUG_DEVICES" : {}
}
</pre>