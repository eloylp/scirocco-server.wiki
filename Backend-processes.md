**IN DEVELOPMENT**

The global data space requires a daemon (writed in C#) that take care about some maintanance tasks.
The design of this daemon must be modular so adding , activating or deactivating tasks must be simple. Also , it would 
be nice if we develop a cli and/or web client.
This is the list of processes that this daemon will support.

* Garbage collector
    * Move processed messages to history data space.
    * Move orphaned in processing messages to history data space.
        * This action could be done when a message is in processing state for a long time. (ttl ?)
* Notifications based on behaviours.
