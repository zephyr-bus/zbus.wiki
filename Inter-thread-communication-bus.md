## Introduction
~~This section targets end users, TSC members, maintainers and anyone else that might
need a quick explanation of your proposed change.~~
Embedded systems are everywhere, playing different roles in our lives. Embedded software grows in complexity as technology evolves over time. To keep up with the increasing complexity, practitioners and researchers put effort into launching numerous development solutions. Zephyr is one of these solutions. However, as the majority of popular RTOSes (take a look at the table below), it has only a limited set of IPC mechanisms making the development hard when dealing with multi-thread systems. Because of that, sometimes developers make coupled code to decrease the solution's number of threads. The communication between threads becomes a nightmare when the system requires a more complex inter-thread communication approach. For example, there is no straightforward way of making a decoupled many-to-many thread communication in Zephyr. Linux solves part of that problem using the [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/), a message bus system, a simple way for applications to talk to one another. I would suggest an alternative message bus with a focus on speed, memory, and energy consumption. 

<div>

RTOS | Shared memory | Message Queue | Stream/Pipe | Mailbox | Event Flag/Signal | Comments | Reference
-- | -- | -- | -- | -- | -- | -- | --
Amazon FreeRTOS | true | true | true | false | true |   | https://freertos.org/a00106.html
Mbed | true | true | false | false | true |   | https://os.mbed.com/docs/mbed-os/v6.15/apis/scheduling-rtos-and-event-handling.html
RIOT | true | true | false | false | false |   | https://doc.riot-os.org/group__core.html
NuttX | true | true | true | false | true | FILE stream is very powerful | https://nuttx.apache.org/docs/latest/reference/index.html
Zephyr | true | true | true | true | true | Event flag is made by k_poll_signal | https://docs.zephyrproject.org/3.0.0/reference/kernel/index.html#data-passing
Azure RTOS (ThreadX) | true | true | false | false | true |   | https://docs.microsoft.com/pt-br/azure/rtos/threadx/chapter4

</div>

### Problem description
~~Why do we want this change and what problem are we trying to address?~~
Based on my knowledge, Zephyr does not offer any IPC able to perform a many-to-many thread communication. There is no straightforward way of making a decoupled many-to-many thread communication in Zephyr. The closest IPC available for that is the mailbox, but it does not deliver the message to many in fact. It delivers to the first reading. Developers must reinvent the wheel all the time they need many-to-many thread communication.

### Proposed change
~~A brief summary of the proposed change - the 10,000 ft view on what it will
change once this change is implemented.~~

Add a fast and decoupled inter-process communication mechanism (message bus, I call that Zbus, from "Zephyr-bus") to Zephyr to make a many-to-many communication model available. Using this IPC, developers will be able to make the thread communication easy even for a many-to-many model. Besides the communications capabilities, in the way it is being proposed, the bus will offer asynchronous, and structured communication with time, space, and synchronization decoupling between the communication entities. Even ISRs (Interrupt Service Routines) will be able to send messages through the bus. The bus, in the current implementation, is made by a static shared-memory portion, semaphores, and message queues working together. 

## Detailed RFC
~~In this section of the document the target audience is the dev team. Upon
reading this section each engineer should have a rather clear picture of what
needs to be done in order to implement the described feature.~~
This RFC describes zbus, a message bus aimed to improve Zephyr threads' communication capabilities. It is implemented based on the publish/subscribe pattern. The message data is transmitted using managed shared-memory approach which provides well suite performance. The figure below illustrates an overview of zbus.

<p align="center" width="100%">
    <img src="https://user-images.githubusercontent.com/35280/169360678-84bed2f3-6917-4370-aa01-ab2f3562efc7.png"> 
</p>

The operations that can be done by threads are only publishing, subscribing, and reading channels. Publish and read operations are done by a thread that wants to change or read the channel message, respectively. In order to know if a channel had its message changed, a thread can subscribe to a channel and receive this notification. Publishing and reading can be done in execution time, but the subscription must be done in compile time

### Proposed change (Detailed)
~~This section is freeform - you should describe your change in as much detail
as possible. Please also ensure to include any context or background info here.
For example, do we have existing components which can be reused or altered.~~
~~By reading this section, each team member should be able to know what exactly
you're planning to change and how.~~

The Figure below presents the details of the zbus internally. For simplicity purposes, there is only an internal thread to keep track of the changes and notify the subscribers when some channel is published. The description of each component is as follows:
* **Event dispatcher** is the thread responsible for monitoring the change queue and sending the notifications to the subscribers' threads. The subscribers are mapped to channels at the subscribers' table;
* **Channel changed queue** is a message queue where after publishing the changed channel's id will be passed. The Event dispatcher uses this message queue to keep the subscribers updated about the channels;
* **Channels** structure stores all the channel data. This is a shared memory portion that would be accessed globally but not directly;
* **Channel** is formed by metadata and message:
    * **Metadata** is the information related to a channel to help the bus to work. Channels can be:
        * **Read-only**: the channel cannot be published. The only way of changing that is by setting an initial message value. It is useful for constants like version;
        * **On change**: with this flag true, the event dispatcher will only notify the threads if the channel's message changes in fact. If someone publishes to the same channel the same message value, the dispatcher will ignore and not notify the subscribers;  
        * **Message size**: that field stores the channel's message size;
        * **Message reference**: that field stores the channel's message reference;
        * **Semaphore**: that field references the semaphore used to manage the channel's access;
        * **Subscribers**: that field stores the channel's subscribers list;
    * **Message** is the information exchanged by threads.

<p align="center" width="100%">
    <img src="https://user-images.githubusercontent.com/35280/169370657-6bb8ac0f-9eaa-430e-a2ad-0d23aed5d08c.png"> 
</p>

The actions available in zbus to a thread are:
* **Subscribe** when a thread needs to keep track of some channel changes, it will subscribe to it (compile-time). When necessary, based on the _On change_ flag, the event dispatcher will notify the subscribers. The notification is only an indication of the changed channel (an id, here is mapped to zb_index_\<channel's name\> value) but not the message. The message reading is a discretionary action made by the subscriber. Sometimes the subscriber does not have an interest in reading the message, but to know it changed. This is done to improve speed and make the thread with higher priority access the message first. All the threads are notified at the same time, but the reaction order of the threads is based on their priority;
* **Publish** when a thread aims to change a channel message, it will publish to it (execution-time). There is a type-checking before this action. If the developer uses a different message type for this action, a compilation error will rise;
* **Read** when a thread is interested in a channel message, it will read from it and retrieve the stored message without changing that (execution-time). The same type-checking made for publishing is done here. 

The type checking for publishing (the reading is similar) is done by the code illustrated as follows:
```c
#define zb_chan_pub(chan, msg, timeout)                                               \
    ({                                                                                  \
        {                                                                               \
            __typeof__(__zb_channels_instance()->chan) chan##__aux__;                   \
            __typeof__(msg) msg##__aux__;                                           \
            (void) (&chan##__aux__ == &msg##__aux__);                                 \
        }                                                                               \
        __ZB_LOG_DBG("[ZBUS] %s pub " #chan " at %s:%d", (k_is_in_isr() ? "ISR" : ""),  \
                     __FILE__, __LINE__);                                               \
        __zb_chan_pub(ZB_CHANNEL_METADATA_GET(chan), (uint8_t *) &msg, sizeof(msg), \
                      timeout);                                                         \
    })

```

#### API description
For using zbus, in its current implementation, the developer needs to define the messages and the channels by creating the ```zbus_messages.h``` and the ```zbus_channels.h``` files. The messages file must contain all the types used to define de messages and the message definition. The channels are defined by setting some values of a macro as in the code as follows: 

```
ZB_CHANNEL(<channel's name>,                           
           <on_change>,                                
           <read_only>,                                
           <message type>,                             
           ZB_CHANNEL_SUBSCRIBERS_QUEUES(<subscribers list>), 
           ZB_INIT(<initial message value>)
)
``` 
The ```<subscribers list>``` is a list of subscribers' message queues. If we want a thread to receive notifications of a channel we need to pass a queue for that. The thread needs to check the queue for knowing the changing events.
The ```<initial message value>``` can be a struct initialization or just a zero for default initialization. For example ```ZB_INIT(.field1 = 10, .field2 = false)```. After the channels definition, zbus will provide the ```zb_channel_index_t``` which is an enum with the channels' ids. The id generated to a channel is ```zb_index_\<channel's name\>``` of the type ```zb_channel_index_t```. Event dispatcher uses these ids to send notifications. 

The publishing and reading actions are executed by calling the macro ```zb_chan_pub(<channel's name>, <message>, <timeout>)``` and ```zb_chan_read(<channel's name>, <message>, <timeout>)```. The fields description are:

* ```<channel's name>```: The name of the channel but with no \";
* ```<message value>```: The value of the channel's message, not its reference. The macro will do what is needed;
* ```<timeout>```: The regular Zephyr timeout. For ISR calls you must use ```K_NO_WAIT```.

#### Example of use
The Figure below illustrates a zbus scenario of use. There are two threads _App Logic_ and _Peripherals_. The available channels are BUTTON and _LED_ both with boolean messages. The subscribers' table indicates the _App Logic_ subscribes to the _BUTTON_ channel and the _Peripheral_ thread subscribes to the _LED_ channel. 

<p align="center" width="100%">
    <img src="https://user-images.githubusercontent.com/35280/169375630-33c5a903-7549-4840-9a0f-f6e16c7fdb51.png"> 
</p>

Messages definition file:
```c
#ifndef _ZBUS_MESSAGES_H_
#define _ZBUS_MESSAGES_H_
#include <zephyr.h>

struct trigger_msg {
    bool status;
};

struct led_state_msg {
    bool on;
};

#endif  // _ZBUS_MESSAGES_H_
```

Channels definition file:
```c
ZB_CHANNEL(BUTTON,                                         /* Name */
           false,             
           false,                                          /* On changes only */
           false,                                          /* Read only */
           struct trigger_msg,                             /* Message type */
           ZB_CHANNEL_SUBSCRIBERS_QUEUES(app_logic_queue), /* Subscribers */
           ZB_INIT(0)                                      /* Initial message value */
)

ZB_CHANNEL(LED,                                              /* Name */
           false,             
           false,                                            /* On changes only */
           false,                                            /* Read only */
           struct led_state_msg,                             /* Message type */
           ZB_CHANNEL_SUBSCRIBERS_QUEUES(peripherals_queue), /* Subscribers */
           ZB_INIT(false)                                    /* Initial message value */
)

```

Assuming a trivial implementation of _App Logic_ thread:
```c
void app_logic_thread(void)
{
    zb_channel_index_t idx = 0;
    struct led_msg led_state = {0};
    while (1) {
        if (!k_msgq_get(&app_logic_queue, &idx, K_FOREVER)) {
            if (idx == zb_index_button) {
                zb_chan_read(LED, led_state, K_MSEC(100));
                led_state.on = !led_state.on;
                zb_chan_pub(LED, led_state, K_MSEC(200));
            }
        }
    }
}

```
Assuming a trivial implementation of the _Peripherals_ thread:
```c
// All the peripherals code is suppressed
void button_pressed(const struct device *dev, struct gpio_callback *cb,
		    uint32_t pins)
{
        struct trigger_msg btn_pressed = {true};
	zb_chan_pub(BUTTON, btn_pressed, K_NO_WAIT);
}

void peripherals_thread(void)
{
    zb_channel_index_t idx = 0;
    struct led_msg led_state = {0};
    while (1) {
        if (!k_msgq_get(&peripheral_queue, &idx, K_FOREVER)) {
            if (idx == zb_index_led) {
                zb_chan_read(LED, led_state, K_MSEC(100));
                // apply current state to the LED
            }
        }
    }
}
// ...

```
The sequence of the activities based on the code above is illustrated as follows. 

<p align="center" width="100%">
    <img src="https://user-images.githubusercontent.com/35280/169386131-acac2c4a-9445-42bb-9a3d-5c8d4431461a.png"> 
</p>

All the sequence starts with the user pressing the button. After that, inside the ISR of the button, the channel _BUTTON_ is published. The bus will notify the _App Logic_ thread through its queue. The _App Logic_ will wake up and change the _LED_ state by reading, inverting the message content and publish again to the _LED_ channel. The following activity is the _Peripherals_ thread being wake-up by the bus indicating the _LED_ channel has been changed. The _Peripherals_ thread reads the _LED_ message and updates the _LED_ state. Using the zbus the developer can easily change/add the source of the toggle action. There is no coupling between the threads.

#### Benefits
In this section I will describe some benefits of using zbus:
1. Increase abstraction: It can perform one-to-one, one-to-many, and many-to-many communication models seamlessly. The developer can only use the zbus for almost all the communication needed. The only limitation here is performance, but for control communication, it seems to be enough (need more performance measurements). 
1. Thread does not need to know the others: The communication is not oriented by the destination, but by the channel. The channel is defined by a struct so it works as an API. We implicitly add an Interface Definition Language to it by using C structs as the message definition. Another cool feature is the type checking during the compile-time avoiding use of wrong message types during publishing and reading;
1. Well-known publish/subscribe pattern: It is getting more common in the embedded systems field with the Internet of Things advent. So I hope there won't be high friction in adopting it;
1. Improve testability: By that, I understand that the developer can easily replace threads by adding stubs or mocks to act as the actual one.  With that, we can increase the observability and controllability of the code when needed by inspecting the message exchanged, and injecting messages respectively;
1. All the communication can be done in an asynchronous reactive way, enabling the system to be easily power efficient.

#### Extensibility 
I started to add an extensible logic to the bus enabling that to be replicated in different targets. So it is possible to replicate the changes from one bus to the other by using some physical communication protocol like serial or BLE. I have, in a previous version of the bus, an example of the code running in a computer and a Nordic board simultaneously. This would not be hard to have here. I have implemented a zbus version for desktop in Python. This feature and code are not part of this RFC. 

<p align="center" width="100%">
    <img src="https://user-images.githubusercontent.com/35280/169591514-fdc81aef-a3af-46f5-9172-a5669186b293.png"> 
</p>

#### Future work
I would imagine the zbus usage will increase the abstraction and reusability of Zephyr threads. A set of correlated channels form a Port, which means this Port has all the APIs needed to use some thread (as a service). A device driver interface could be written using zbus, it would be easy to use, without adding extra driver API calls to the user code. The sensor driver API would be an example. The fetch, the data, and other related things could be channels. Image the code below could be real:
```c
// ...
void button_pressed(const struct device *dev, struct gpio_callback *cb,
		    uint32_t pins)
{
    struct trigger_msg fetch = {true};
    zb_chan_pub(BME280_SENSOR_FETCH, fetch, K_NO_WAIT);
}
void some_thread(void)
{
    zb_channel_index_t idx = 0;
    struct bme280_msg sensor_data = {0};
    while (1) {
        if (!k_msgq_get(&some_thread_queue, &idx, K_FOREVER)) {
            if (idx == zb_index_bme280_sensor_fetch_done) {
                zb_chan_read(BME280_SENSOR_DATA, sensor_data, K_MSEC(100));
                // you can read sensor data by:
                // sensor_data.temp
                // sensor_data.press
                // sensor_data.humidity
            }
        }
    }
}
// ...
```
Maybe all the repetitive and error-prone initialization of devices could be done by the driver and started only by the DTS. No sensor API calls and no sensor initialization code are needed. Just the "service" enabled in DTS and everything running properly. It would be necessary to add an abstraction layer on top of the bus which initializes and manage the "BME280 sensor service". I did that for GNSS, in my tests, and I could change the GNSS module with no changes on the consumer side. The "GNSS service API" can still be the same, only the adapter had to change. I am from both industry and academy, I am a Ph.D. candidate right now, and my work is to define an architecture that enables great maintainability and abstraction by using some software engineering techniques, and zbus is part of that. This example of the sensor abstraction is a drop of that. 
 
### Dependencies
~~Highlight how the change may affect the rest of the project (new components,
modifications in other areas), or other teams/projects.~~
The implementation depends only on semaphores and message queues. The rest of the code is plain C and there is no dynamic allocation there. 

### Concerns and Unresolved Questions
~~List any concerns, unknowns, and generally unresolved questions etc.~~
The main concerns about the solution:
* The heavy use of preprocessor may generate unreadable compilation errors when the developer makes some mistake;
* There is no pub/sub loop checking. It is not an easy task considering that can occurs in a chain of calls. If a thread is subscribed to a channel and published to it, maybe a high priority loop will occur (the event dispatcher must have a high priority) causing a kind of starvation;
* The bus is not made for streaming purposes. It would be used for control messages only. It will be necessary to measure performance;
* It will increase the footprint of the solution. Each channel allocates the message structure and a metadata portion of 32 bytes. Each subscriber will allocate a message queue to receive change notifications;
* I have implemented systems using this before, and the results were very interesting for me. But the code needs a lot more tests. I did some initial tests but, it must have plenty more. 

## Alternatives
~~List any alternatives considered, and the reasons for choosing this option
over them.~~
I could not find any direct alternative able to run in constrained devices with this kind of set of features. 

## Initial implementation
The current implementation is made using a lot of preprocessor macros and possibly will be changed. This is a simple implementation and a proof of concept of the bus. You can take a look at the PoC code [here](https://github.com/zephyr-bus/zbus).

## References 
1. Patrick Th. Eugster, Pascal A. Felber, Rachid Guerraoui, and Anne-Marie Kermarrec. 2003. The many faces of publish/subscribe. <i>ACM Comput. Surv.</i> 35, 2 (June 2003), 114–131. https://doi.org/10.1145/857076.857078