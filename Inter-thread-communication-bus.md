## Introduction
~~This section targets end users, TSC members, maintainers and anyone else that might
need a quick explanation of your proposed change.~~
Embedded systems are everywhere, playing different roles in our lives. Embedded software grows in complexity as technology evolves over time. To keep up with the increasing complexity, practitioners and researchers put effort into launching numerous development solutions. Zephyr is one of these solutions. But Zephyr, as the majority of the RTOSes available, has only a limited set of IPC mechanisms making the developer's life hard when dealing with multi-thread systems. Because of that, many developers make coupled code to decrease the solution's thread count. The communication between threads becomes a nightmare when the systems require a more complex inter-thread communication is needed. There is no straightforward way of making a decoupled many-to-many thread communication in Zephyr. 


### Problem description
~~Why do we want this change and what problem are we trying to address?~~
The many-to-many thread communication model is not easy to reach using the available Zephyr IPCs. There is no straightforward way of making a decoupled many-to-many thread communication in Zephyr. The closest IPC available for that is the mailbox, but it is really simple and does not deliver the message to many in fact. It delivers to the first reading. Developers must reinvent the wheel all the time they need many-to-many thread communication.


### Proposed change
~~A brief summary of the proposed change - the 10,000 ft view on what it will
change once this change is implemented.~~
Add a fast and decoupled inter-process communication mechanism (I call that Zbus, from "Zephyr-bus") to Zephyr to make a many-to-many communication model available. Using this IPC, developers will be able to make the thread communication easy even for a many-to-many model. Besides the communications capabilities, the way I am proposing the bus will make the communication asynchronous, structured, and with time, space, and synchronization decoupling between the communication entities. Even ISRs (Interrupt Service Routines) will be able to send messages through the bus. The bus (in the current implementation) is made by a static shared-memory portion, semaphores, and message queues working together. 

## Detailed RFC
~~In this section of the document the target audience is the dev team. Upon
reading this section each engineer should have a rather clear picture of what
needs to be done in order to implement the described feature.~~

### Proposed change (Detailed)
~~This section is freeform - you should describe your change in as much detail
as possible. Please also ensure to include any context or background info here.
For example, do we have existing components which can be reused or altered.~~
~~By reading this section, each team member should be able to know what exactly
you're planning to change and how.~~

### Dependencies
~~Highlight how the change may affect the rest of the project (new components,
modifications in other areas), or other teams/projects.~~

### Concerns and Unresolved Questions
~~List any concerns, unknowns, and generally unresolved questions etc.~~

## Alternatives
~~List any alternatives considered, and the reasons for choosing this option
over them.~~

## References 
1. Patrick Th. Eugster, Pascal A. Felber, Rachid Guerraoui, and Anne-Marie Kermarrec. 2003. The many faces of publish/subscribe. <i>ACM Comput. Surv.</i> 35, 2 (June 2003), 114–131. https://doi.org/10.1145/857076.857078