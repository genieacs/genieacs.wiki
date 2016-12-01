Provisions are a new feature introduced in v1.1 to solve the problem of implementing a complex device provisioning work flow. A provision is a sandboxed Javascript code that is executed on a per device basis. Apart from a few built-in functions, the code is standard ES6 code executed in strict mode.

Provisions are mapped to devices using presets. Note that the added performance overhead when using provisions as opposed to simple preset configuration is relatively small. Anything that can be done through preset configuration can be done in a provision script. In fact, old configuration format is still supported mainly for backward compatibility and it is recommended to use provisions for all configuration.

# Built-in functions

### declare(path, timestamps, values)

TODO

### clear(path)

TODO

### commit()

TODO

### ext(command)

TODO

# Path format

A parameter path may contain a wildcard (*) or an alias filter ([name:value]). A wildcard segment in a parameter path will apply the declared configuration to zero or more parameters that match the given path where the wildcard segment can be anything.

An alias filter is like wildcard, but additionally performs filtering on child parameters based on the key-value pairs provided. For example, the following path:

  InternetGatewayDevice.WANDevice.1.WANConnectionDevice.1.WANIPConnection.[AddressingType:DHCP].ExternalIPAddress

Will return a list of ExternalIPAddress parameters (0 or more) where the sibling parameter AddressingType is set to DHCP.

This comes in handy when the exact parameter path may be different from device to another. It is possible to use more than one key-value pair in the alias filter. It's also possible to use multiple filters or use a combination of filters and wildcards.

# Creating/deleting object instances

Given the declarative nature of provisions, we cannot explicitly tell the device to create or delete an instance under a given object. Instead, we specify the number of instances we want there to be and based on that GenieACS will determine whether or not it needs to create or delete parameters. For example, the following declaration will ensure we have one and only one WANIPConnection object:

    declare("InternetGatewayDevice.WANDevice.1.WANConnectionDevice.1.WANIPConnection.*", {}, {path: 1});

Note the wildcard at the end of the parameter path. It is also possible to use alias filters as the last path segment which will ensure the declared number of instances is satisfied given the alias filter.
