In the following we will review the lifecycle of a message from its point of view, as well as what ways or decisions can achieve.
Along this steps, metadata of messages will be updated as described in [Headers and endpoints section](Headers-and-endpoints) .

1. A message is pushed to the global data space.
    * The message is on 'pending' or 'scheduled' state.
    * It can be reviewed (read only) by sender / receiver.
    * It can only be updated by sender.
         * Only the payload.
    * It can be deleted at any moment by sender.
    * The server will not send it to any consumer, until the specified UTC date were reached.

2. The message is pulled down from global data space
    * Its status now is 'processing' .
    * It cannot be removed or updated.
    * It can be confirmed only by consumer or destination node.

3. The message is confirmed by consumer.
    * Its status now is 'processed'.
    * It cannot be removed or updated.
    * Its marked as available for other backend system processes.

4. The messages is processed by backend systems
    1. The message will be moved to the history data space
          * In development.
          * It could moves old messages in processing state that werent confirmed by consumers.
          
[This](https://drive.google.com/file/d/0ByG99AaqZZZMeHFDQ2dSZi1OVWM/view) flow diagram try to explain this flow.
    



    

