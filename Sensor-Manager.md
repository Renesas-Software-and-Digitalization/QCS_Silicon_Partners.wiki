# Overview
Sensor Manager (SM) is a module that performs the interfacing between sensor and application. It abstracts and unifies sensor interfaces, automates sensor reading and provides a unified interface for applications to consume sensor data.

By using SM Renesas aims on simplifying how new sensors and applications are supported within the Quick-Connect Studio platform.

The diagram below shows the basic concept: an application can be designed independently of the sensors integrated to the system, SM provides an API that allows the application to query which sensors are installed and read data from the sensors at a pace that is configurable for each sensor.

<img src="https://github.com/user-attachments/assets/01fcb28f-4edc-48cc-9b20-fe3a08b12944" width="500" height="500">

The architecture allows sensor providers to deliver drivers and simple thin-layer HALs that performs the required interface between SM and the driver. This allows the drivers to be kept generic and reusable beyond the scope of the SM, while the thin-layer HAL performs all the required interfacing expected by SM.

# Sensor Framework and API
## Sensor Definition File
Sensor Manager abstracts sensors by using one special file (common to all sensors) plus a thin-layer specific to each sensor driver. In this special file (sm_define_sensors.inc) we can define three different parameters:
1. **DEFINE_SENSOR_TYPE**: this property is used for defining physical quantities or environmental parameters to be measured by a sensor. For instance, you can define a new sensor type for TEMPERATURE or for ACCELERATION. You only have to define a new sensor type if one is not already defined. Along with the type, the property also allows specifying a standard unit and a path (or topic) for sensor data publishing. These properties can be automatically consumed by the application base on the sensor type.
2. **DEFINE_SENSOR_DRIVER**: defines a sensor driver to be used in the system. In order for Sensor Manager to interface with the sensor driver it is mandatory that the driver is included here. Note that the name used here must also prefix of the functions in the thin-layer HAL file. So for instance, if you define a driver with DEFINE_SENSOR_DRIVER(my_driver), your thin-layer file must define functions that start with "my_driver", ie.: my_driver_open.
3. **DEFINE_SENSOR_INSTANCE**: this is the most important parameter as it creates an instance of the sensor. DEFINE_SENSOR_INSTANCE has multiple parameters:
   - **Sensor type**: must be one of the types defined with DEFINE_SENSOR_TYPE;
   - **Sensor virtual address**: the sensor 8-bit address when used in a bus system (ie.: I2C). This parameter is passed to the thin-layer HAL and that code can translate this virtual address into a physical address to be passed to the sensor driver.
   - **Sensor channel**: allows specifying one of the internal channels when multiple channels are available on the same sensor. This is used for instance in a humidity sensor that measures temperature and humidity.
   - **Sensor driver**: the driver name defined with DEFINE_SENSOR_DRIVER. This is how Sensor Manager knows with driver to use with this instance of sensor.
   - **Multiplier**: this is a 32-bit signed integer that is used for scaling the sensor output data. The multiplier factor is applied after the offset and before the divider.
   - **Divider**: this is a 32-bit signed integer that is used for scaling the sensor output data. The divider factor is applied after the multiplier.
   - **Offset**: this is a 32-bit signed integer that is used for scaling the sensor output data. The offset is added to the sensor data before the multiplier is applied.
   - **Interval**: a 32-bit interval for polling the sensor (in milliseconds). Set this property to zero when the sensor is expected to stream data without poll from SM.

This is what a typical sm_define_sensors.inc file looks like:

<img src="https://github.com/user-attachments/assets/6d909800-743e-4a7b-96eb-a1148537b330" height="500">

## Thin-layer Sensor API
The sensor API that must be implemented by the thin-layer HAL is very simple and yet powerful.

The following functions are currently supported by the sensor API:

* **open**(address, channel) - this function is mandatory and is called by SM during the initialization phase. The address parameter is used when multiple instances of the sensor are expected to co-exist in the same bus (ie.: two or more I2C sensors in the same bus). The channel parameter is used for specifying the internal channel in a sensor that has multiple channels (ie.: a humidity sensor that reports humidity and temperature). The parameters are automatically passed by SM and whether they are used by the driver or not is implementation defined. This function returns a special handle that is used by SM to instantiate the sensor. Note: in a sensor with multiple channels, there will be one open call per channel. The thin-layer driver must properly handle the multiple calls. In most cases that means opening the hardware driver only once and assigning the virtual channels to physical channels as needed.
* **close**(handle) - this function is used for closing the sensor, it receives one parameter (handle) which can be used to detect which address or channel is being closed by SM. Note that close must track the number of channels opened and only completely close the driver once all channels are closed.
* **read**(handle) - this function is used for reading sensor data from the sensor. It receives a handle which can be used to determine which sensor address and/or channel is being requested. It returns a signed 32-bit integer (int32_t). Note that this call is expected to be non-blocking! If the sensor cannot deliver the reading without blocking the caller, it must implement a state machine or a flag that can be used to notify SM when sensor data is available.
* **fsm**() - this function can be used when the sensor requires the implementation of a state machine that must be periodically called in order for it to work properly. This is optional and if implemented, the state machine must not block the caller.
* **get_flag**(handle) - this function can be used when the sensor implements asynchronous reading operation. In this case it must implement an internal flag that is set to 1 when new data is available for reading with the read() function.

Keep in mind that the functions above must be prefixed by the sensor name when implemented in the thin-layer HAL file. So, as mentioned before, if a sensor driver is defined as "my_driver", the API above should be implemented as: my_sensor_open(), my_sensor_close(), my_sensor_read() and so on.

**Note: no function in the thin-layer HAL is allowed to block SM! This is mandatory!**

What about the naming of the thin-layer HAL file? There is no rigid rule for naming them, but it is a good practice to name them with the same driver name used in the prefix of the functions.

## Sensor Handle
Sensor manager relies on a structure called handle to create internal instances of each sensor in the system. A handle is composed of three fields:

* **channel** - an 8-bit field used for distinguishing which internal channel of the sensor is being referred. This is useful when a sensor has multiple channels (ie.: an ADC with multiple voltage channels, a humidity sensor with a temperature and humidity channel, etc. If the sensor has only one channel, leave this field as zero.
* **address** - an 8-bit field used for distinguishing multiple instances of the same sensor. This is useful when multiple instances of the same sensor are installed in the system (ie.: multiple I2C sensors).
* **internal** - a 16-bit field used internally by SM. This field is assigned at runtime by SM according to the driver that is mapped to the sensor instance.
Note: SM handle definition lives in its own file sm_handle.h. This is intended for removing any driver dependency from the sensor manager, or in other words, a driver cannot depend on SM but SM can (and does) depend on drivers.

# Application API
Sensor manager also provides a powerful API to enable applications to consume sensor data in a very abstracted way. We split the application API into two categories: SM management and sensor consumption.

## SM Management API
This is a very simple API that allows the application to initialize and run SM:

* **sm_init()** - initializes sensor manager. This creates all sensor instances and prepares SM for running. The initialization also resets internal indexes used for querying sensor handles (see **sm_get_sensor_handle**).
* **sm_run()** - runs the sensor manager state machine. Must be called periodically (at least once every millisecond or more). This function is non-blocking and can exist as part of a larger super-loop.

## Sensor Consumption API
This API is intended to allow applications to streamline sensor data consumption and abstracting the complexity and implementation details of sensors connected to the system.

* **sm_get_total_sensor_count()** - returns the number of sensors currently installed in the system. This only considers the sensors assigned to SM.
* **sm_get_sensor_handle(type)** - returns a handle to a sensor of the specified type. This is an iterative function, so each call returns the handle for the next sensor, if one is available, or it returns an invalid handle if no more sensors of that type are available. Changing the type parameter in the middle of an iteration (meaning before an invalid handle is returned) results in undefined behavior. The internal indexer used by this function is automatically reset at the end of an iteration (an invalid handle is returned) or when SM is initialized. 
* **sm_read_sensor(handle, * data)** - reads the latest data from the specified sensor. This can be used by the application for polling sensor data from SM. The value returned (via data pointer) is a signed 32-bit integer. This function also returns the sensor status sm_sensor_status.

There are functions for querying SM for sensor properties such as scaling, unit and path: 

* **sm_get_sensor_scaling(handle, scaling)** - returns (on the scaling parameter) the scaling factors to be applied to the sensor data in order to get the desired unit (as configured in the sensor definition file).
* **sm_get_sensor_id(handle)** - returns a string with the sensor identifier. This is the same name assigned to the driver using **DEFINE_SENSOR_DRIVER**.
* **sm_get_sensor_type_by_handle(handle)** - returns the type of the sensor specified by handle.
* **sm_get_sensor_unit_by_type(type)** - returns a string with the sensor unit for a sensor type.
* **sm_get_sensor_unit_by_handle(handle)** - returns a string with the sensor unit for a specific sensor handle.
* **sm_get_sensor_path_by_type(type)** - returns the publication path (also known as topic) for a sensor type.
* **sm_get_sensor_path_by_handle(handle)** - returns the publication path (also known as topic) for a specific sensor handle.

It is also possible to register a callback that is called whenever there is data available to it. This allows the application to receive sensor data asynchronously.

* **sm_register_callback_by_handle(handle, callback)** - registers a callback to get called when the sensor with the specified handle has new data.
* **sm_register_callback_by_type(type, callback)** - registers a callback to get called when any sensor of the specified type has new data.
* **sm_register_callback_any_type(callback)** - registers a unified call back that gets called when any sensor has new data.

## Application Interface
There are multiple ways an application can get sensor data from Sensor Manager:

* By calling the read() function.
* By registering a callback for a given sensor handle.
* By reading from a queue (when an RTOS is used).

The callback format used by sensor manager is very simple and available as a typedef type **sm_callback**. It is a function that receives three parameters and returns void:

* handle - the first parameter passed to the callback is the sensor handle, this allows the callback code to determine which sensor is publishing data.
* sensor_data - the second parameter is a pointer to an unsigned 8-bit pointer which stores the sensor data.
* length - the third parameter is the length, or number of bytes, of that data present in the buffer. For most sensors length is always 4 as the sensor data is a 32-bit signed integer.

On RTOSes, Sensor Manager publishes sensor data to a queue using a sm_sensor_data type which comprises:

* handle - this allows the application code to determine which sensor is publishing data.
* data - signed 32-bit sensor data.

# Adding a New Sensor
The procedure for adding a new sensor to SM comprises the following steps:

* Writing a thin-layer module that implements at least open(), close() and read() operations.
* Defining the sensor type, unit and desired path (publishing topic) to be used by the sensor, along with driver name and sensor instances (file sm_define_sensors.inc).
* Optional: add an application callback (if a generic callback is not suitable for the sensor) or a queue receiver (if an RTOS is used) in order to consume sensor data.
