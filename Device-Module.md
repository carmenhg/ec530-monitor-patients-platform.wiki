# DEVICE Module Description
This module serves as an interface between 3rd party devices for patient monitoring to connect to our system. Devices include: thermomether, scales, blood pressure, pulse, oximeter, etc. 

# API methods 
The following methods build the module and take care of data management and error handling. 

## register_device
<span style="color:orange">POST</span>

Registers a new device into our system. It makes it available for usage with the users.

*register_device(device_type, device_identifier)*

Inputs:
- device_type: allowed devices that are preset by our system
- device_identifier: device MAC address 

Outputs:
A confirmation json structure that will include the device's id set up by the system alongside with the other provided information as input
```
{
    "reg_device_id": string,
    "device_identifier" : string,
    "type": string
}
```

In the case of an <span style="color:red">ERROR</span> the function returns a message to the user that the device cannot be registered. 

Sample Call:
Send a POST request to the server with the needed input 
```
{
    "device_type" : "thermometer",
    "device_identifier" : "aa:bb:cc:dd:ee:ff"
}
```

## assign_device
<span style="color:blue">PUT</span>

Assigns one of the registered devices to a patient for measurement and data usage.

*assign_device(device_id, user_id)*

Inputs: 
- device_id: this value is returned when the device is successfully registered
- user_id: id of user that the device will be assigned to 

Outputs:
A confirmation message to let know that the device was successfully assigned to the user

In the case of an <span style="color:red">ERROR</span> the function returns a message to the user that the user cannot be assigned a device.

Sample Call:
Send a PUT request to the server with the needed input 
```
{
    "device_id" : "<previously_generated_string>",
    "user_id" : "<previously_generated_string>"
}
```

## pull_data
<span style="color:GREEN">GET</span>

Retrieves the saved data given the search input. There are two options for this:
- retrieve all data that has been saved by a single device
- retrieve all data that has been saved for a single user 

*pull_data(device_id, user_id)*

Inputs:

**Only one input at a time is allowed. The function will not return results for both inputs**
- device_id: this value is returned when the device is successfully registered
- user_id: id of user that the device will be assigned to 

Outputs:
A json structure with the requested data. 
Example, given device_id: "abcd"
```
[
    {
        "device_id": "abcd",
        "user_id" : "<user_one>",
        "type": "temp",
        "measurement": "100",
        "timestamp": "16:47"
    },
    {
        "device_id": "abcd",
        "user_id" : "<user_one>",
        "type": "temp",
        "measurement": "101",
        "timestamp": "17:54"
    },
    {
        "device_id": "abcd",
        "user_id" : "<user_two>",
        "type": "temp",
        "measurement": "98",
        "timestamp": "19:55"
    }
]
```

In the case of an <span style="color:red">ERROR</span> the function returns a message to the user that the inputs are incorrect.

Sample Call: 
```
{
    "device_id" : "abcd",
    "user_id" : null
}
```

## push_data
<span style="color:orange">POST</span>

Pushes new readings to database. 

*push_data(device_id, user_id, device_type, measurement, timestamp)*

Inputs:
- device_id: this value is returned when the device is successfully registered
- user_id: id of user that device has measurements for 
- device_type: what type the device is from the allowed types
- measurement: data readings
- timestamp : when the readings were taken

Outputs:

A confirmation message that the operation was successful. 

In the case of an <span style="color:red">ERROR</span> the function returns a message to the user explaining what parameter was wrong. 

Sample Call:
```
{
    "device_id" : "<previously_generated_value>",
    "user_id" : "<user_id>",
    "device_type": "thermometer",
    "measurement": "101",
    "timestamp" : "12:34"
}
```
