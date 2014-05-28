_auth.js_ acts as the authentication configuration file and is stored in _/path_to_genieacs/config/_. In this folder there's also a backup file of the main(/default) config (_auth-sample.js_).

Authentication can be achieved on both directions, from CPE to ACS and, vice versa, from ACS to CPE. Within the <i>InternetGatewayDevice.ManagementServer.</i> Object, there are 2 pairs of authentication parameters defined.

CPE to ACS:

InternetGatewayDevice.ManagementServer.Username
InternetGatewayDevice.ManagementServer.Password

ACS to CPE:

InternetGatewayDevice.ManagementServer.ConnectionRequestUsername
InternetGatewayDevice.ManagementServer.ConnectionRequestPassword

Currently, authentication from ACS side (to CPE) is not implemented yet, so GenieACS will accept any connection via HTTP/HTTPS. This is a feature what will be implemented in the (near) future. But <i>auth.js</i>is the configuration file for ACS to CPE, a.k.a authentication on connection request, communication. While in default state, no username/password is stated

<pre>
exports.connectionRequest = function(deviceId) {
  // return username/password pair for a given device
  return ["", ""];
}
</pre>
