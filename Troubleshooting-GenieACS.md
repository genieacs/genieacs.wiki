### I get a cookie error from the CPE ###
Edit the config/config.json file and add the following parameter

    "COOKIES_PATH" : "/"

Finally, restart the genieacs-cwmp process.

### My CPE only understands 0/1 values for SendParameters, not true/false ###

One solution is to enable it globally, changing a line of the script file soap.coffee as [this user](http://comments.gmane.org/gmane.network.genieacs.user/526) recommends.

Another way is to perform the insertion via API with a command like the following:

    curl -i 'http://localhost:7557/devices/XXXXXX-YYY-ZZZZZZZZZZZZZ/tasks?connection_request' -X POST --data '{"name":"setParameterValues", "parameterValues":[["InternetGatewayDevice.WANDevice.2.WANConnectionDevice.1.WANPPPConnection.1.Enable", "1", "xsd:boolean"]]}'

So the system still has enabled true/false by default for the GenieACS-GUI web.
