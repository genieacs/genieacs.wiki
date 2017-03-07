Extensions are a way to allow you to incorporate custom code into you GenieACS provisioning process. An extension is a custom piece of Javascript which can be called from your provisioning script.

The script must be created in the <genieacs home>/config/ext/ directory. (you'll have to create the /ext/ directory)

The script should consist of one or more functions, and exit using the provided callback. For example;

`function getSIP(d, callback) {`  
        `let SIPParms = {`  
			`username: "48934567",`  
			`password: "bleah"`  
		`};`  
        `callback(null, SIPParms);`  
`}`  

`exports.getSIP = getSIP;`

The first parameter on the callback is an error value. Set this to something sensible to return an error to the provision script.
You can call other functions or load other scripts from the same directory to perform complex functions. Any modules you install into genieacs can be used from the extension scripts. (For Example, ldapjs)

To call the above script, create a provision script which contains the instruction;  
`ext("script","function","arg1",..."argn");`  
script is the name of your extension script (excluding the .js suffix)  
function is the function within your extension script  
args are any arguments you want to pass  
For example;  
`let serial = declare("InternetGatewayDevice.DeviceInfo.SerialNumber", {value: 1});`  
`let resp = ext("testext", "getSIP", serial.value[0]);`  
`declare("InternetGatewayDevice.ManagementServer.Username", {value: 1},`  
  `{value: resp.username});`  
`declare("InternetGatewayDevice.ManagementServer.Password", {value: 1},`  
  `{value: resp.password});`  