# class Server
This class is only intended as a basis for other server classes and is therefore of no use to you.


# class LXCServer
This class is based on the [Server](#class-server) class and will be used in the future to read data from your LXC server. Since this is not yet supported by the API, this class has no use at the moment

# class KVMServer
This class is based on the [Server](#class-server) class and is used to read data from your KVM server using your server id and your api token.

A simple example:
```py
#the id of your server
server_id = 123
#your api token
api_token = 'g2hj2ja3-19a8-109g-bd39-2f358hjeu41k'
#create a instance of the KVMServer class
kvm = KVMServer(server_id, api_token)
```

**Methods:**
- `getServerData()` -> returns an instance of the [KVMServerData](#class-kvmserverdata) class
- `getJson()` -> Returns the API's JSON response
- `getApiEndpoint()` -> returns the API endpoint for KVM - Server


# class ServerData
This class is only intended as a basis for other server data classes and is therefore of no use to you.

# class LXCServerData
this class is based on the [ServerData](#class-serverdata) class and contains all data about your server. Since the API only supports KVM Server so far, the class is useless for you


# class KVMServerData
This class is based on the [LXCServerData](#class-lxcserverdata) class and contains all the information about your KVM server.

Here is a simple example of how to use it:
```py
#get the KVMServerData class with your KVMServer class
kvm_data = kvm.getServerData()

#print the current state of your server
print(kvm_data.state)

#Print the complete server data
print(kvm_data)
```

**Variables:**
- `name` -> the name of your server
- `max_disk` -> the disk size in bytes
- `expire_date` -> a instance of the [ExpireDate](#class-expiredate) class
- `cpu` -> Number of cpu cores
- `mem` -> used ram in bytes
- `mem_free` -> free ram in bytes
- `mem_total` -> total available ram
- `net_in` -> incoming network traffic
- `net_out` -> outcoming network traffic
- `uptime` -> the server uptime in seconds
- `state` -> the current state of your server


# class ExpireDate
This class contains various formatting with the expiry date of your server

**Variables:**
- `string` the expire date formatted as a human-readable string
- `unix` the expire date formated as unix time stamp
- `days` the remaining days until the expiry date



# Exceptions

- ## UnauthorizedError
    Based on python's IOError\
    **This error is thrown when:**
    - You are using an invalid api token
    - You are not authorized to access the specified server with the api token used
---
- ## InvalidParameterError
    Based on python's IOError\
    **This error is thrown when:**
    - it is recognized that one of the given parameters is invalid
---
- ## MissingParameterError
    Based on the [InvalidParameterError](#invalidparametererror)\
    **This error is thrown when:**
    - a required parameter was not specified


# Util Methods
- `convert_size(bytes: int)` Converts bytes to a human-readable string
- `convert_millis(millis: int/str)` Converts milliseconds to seconds, minutes, hours and days
- `convert_millis_to_string(millis: int/str)` Converts milliseconds to a human-readable string
- `isBlank(s: str)` returns true if the string is None, is empty, or contains only spaces. otherwise false is returned
