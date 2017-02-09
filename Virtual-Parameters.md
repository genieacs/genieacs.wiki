Virtual parameters are user-defined parameters whose values are generated using
custom Javascript code. Virtual parameters behave just like regular parameters
and appear in the data model under "VirtualParameters." path.

The execution environment for virtual parameters is almost identical to that of
provisions. See [provisions](https://github.com/zaidka/genieacs/wiki/Provisions)
for more details and examples. The only differences between the scripts of
provisions and virtual parameters are:

- Virtual parameter scripts don't have the varialbe *args*.
- Virtual parameter scripts have the variables *timestamps* and *values*. These
variables are objects where the key is the attribute name and the value is the
declared threshold timestamp, or in the case of *values*, the value being set.
- Virtual parameter scripts must return an object containing the attributes
of this parameter.

```javascript
// Example: Unified MAC parameter across different device models
let m = "00:00:00:00:00:00";
let d = declare(
  "Device.WANDevice.*.WANConnectionDevice.*.WANIPConnection.*.MACAddress",
  {value: Date.now()});
let igd = declare(
  "InternetGatewayDevice.WANDevice.*.WANConnectionDevice.*.WANPPPConnection.*.MACAddress",
  {value: Date.now()});

for (d.size) {
  for (let p of d) {
    if (p.value[0]) {
      m = p.value[0];
      break;
    }
  }  
}
else if (igd.size) {
  for (let p of igd) {
    if (p.value[0]) {
      m = p.value[0];
      break;
    }
  }  
}

return {writable: false, value: [m, "xsd:string"]};
```

```javascript
// Example: Expose an external value as a virtual parameter
let serial = declare("DeviceID.SerialNumber", {value: 1});
if (values.value) {
  ext("example-ext", "set", serial.value[0], values.value[0]);
  return {writable: true, value: [values.value[0], "xsd:string"]};
}
else {
  let v = ext("example-ext", "get", serial.value[0]);
  return {writable: true, value: [v, "xsd:string"]};
}
```
