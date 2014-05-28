_auth.js_ acts as the authentication configuration file and is stored in _/path_to_genieacs/config/_. In this folder there's also a backup file of the main(/default) config (_auth-sample.js_).

Authentication can be achieved on both directions, from CPE to ACS and, vice versa, from ACS to CPE. Within the <i>InternetGatewayDevice.ManagementServer.</i> Object, there are 2 pairs of authentication parameters defined.

<u>CPE to ACS:</u><br><br>
<i>
InternetGatewayDevice.ManagementServer.Username
InternetGatewayDevice.ManagementServer.Password
</i><br><br>
<u>ACS to CPE:</u><br><br>
<i>
InternetGatewayDevice.ManagementServer.ConnectionRequestUsername
InternetGatewayDevice.ManagementServer.ConnectionRequestPassword
</i><br><br>
Currently authentication from ACS side (to CPE) is not implemented, yet. GenieACS will accept any incomming connection via HTTP/HTTPS and respond to it. This is a feature which will be implemented in the (near) future though.

The configuration file <i>auth.js</i> is used for ACS to CPE, connection request, authentication. While in default state, no username/password is stated.

<pre>
exports.connectionRequest = function(deviceId) {
  // return username/password pair for a given device
  return ["", ""];
}
</pre>

