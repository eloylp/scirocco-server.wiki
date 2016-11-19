
## Scirocco custom HTTP headers

This headers are the metadata of the message and request body is the message payload. Very obvious and respectful.
Major of scirocco headers represent the metadata that is stored in MongoDB around the message payload.

#### Headers that can be (in some circunstances) modified by user

 * Scirocco-Node-Source         
    * Identifies what node make the request.
 * Scirocco-Node-Destination    
    * The node who will receive this message.
 * Scirocco-Status              
    * Status of the message, options are 'scheduled', 'pending', 'processing', 'processed'
 * Scirocco-Topic               
    * For the future persistent multicast publish and subscribe model .
 * Scirocco-Scheduled-Time
    * The date that message will be available to consumers.
 * Scirocco-Error-Time
    * Stablished by consumer, a message could be returned to queue.
 * Scirocco-Payload-Type
     * This header its for free use by the user, he/she/it must tell the later consumer how to handle the received data.
         * Its limited to 50 characters.
         * If you omit this header it will be copied from Content-Type header. 
    
#### Headers that are only setted by the server

 * Scirocco-Id                  
    * The id of the actual message.
 * Scirocco-Tries               
    * Incremental integer on each pull operation.
 * Scirocco-Update-Time
    * The last update date in message.
 * Scirocco-Created-Time
    * Message creation time. 
 * Scirocco-Processing-Time
    * The date that message has been pulled.
 * Scirocco-Processed-Time
    * The date that message was confirmed


**Some headers are always needed.**

 * Authorization - The master token of the server.
 * Content-Type  - We always have to set the Content-Type header.
 * Scirocco-Node-Source - Your hexadecimal node id (in future will be mongo Object id.)

## Endpoints

 * **/messageQueue**
    * **GET** - Retrieving messages from global dataspace.
    
        * If two consumers owns the same Scirocco-Node-Source , they will fall in race condition consuming messages.
        * If you have pushed a binary file, it will be stored as binary but you will get a base64 representation pulling it.
        * 200 The operation will retrieve a message emited to your node in FIFO fashion.
            * Metadata updated
                * **Scirocco-Status** will be marked as 'processing'. 
                * **Scirocco-Processing-Time** will be updated with current time.
                * **Scirocco-Tries** will increment its value by one.
        * 204 The server has no messages pending.
        
    * **POST** - Submitting messages to global data space.
        * Message payload must be pushed in request body.
        * You need to specify a destination, making use of **Scirocco-Node-Destination** header.
        * You can post messages in 'pending' and 'scheduled' **Scirocco-Status**. By default 'pending' its assumed.
        * If you push a message in schedule state it is mandatory that you specify the **Scirocco-Scheduled-Time** header.
            * Schedule time must be in UTC.
            * Schedule time must be in future.
        * Optionally you can specify the **Scirocco-Payload-Type** (see above explanation about this header).
        * 201 The message was pushed. It will return the pushed message as was stored with updated metadata by server.
        * 400 If some of the validation rules fails. It will show you what fields are wrong.
        * 413 If the payload exceeds the maximum payload setting.

 * **/messageQueue/:message_id/ack**
 
     *  **PATCH** - Confirming messages in global data space.
         * You only can confirm a message that is in 'processing' state.
         * 200 operation succeed. Will return the message with its new info.
             * Metadata updated
                 * **Scirocco-Status** will be marked as 'processed'.
                 * **Scirocco-Update-Time** will be updated with current UTC time.  
         * 404 If that message cannot be found. It could be in different state than 'processing'.
 
 * **/messages**
 
     * **GET** - Review messages in read only.
         * Will return messages to/from this node ordered by creation time. Its limited by a config param.
         * You can limit the results adding a query string parameter 'limit'.For example, /messages?limit=10 .
         * 204 if no message present to/from this node.
         
     * **DELETE** - Permanent remove of all messages.
         * You only can remove messages that you have sended.
         * You only can remove messages that are in 'scheduled' or 'pending' state.
         * Will remove all message from / to this node. Its a hard reset of the actual node.
         * This operation cannot be undone.
         * 200 if succeeded. Will return the number of deleted elements.

 * **/globalDataSpace**
 
     * **DELETE** - Removes all messages in global data space.
         * 200 will return the number of deleted messages.
         
 * **/messages/:message_id**
 
     * **GET** - Review a message in read only.
         * Will retrieve a message from global data space without modifying it.
         * Only can inspect message that are come to / belong to this node.
         * 200 means a successful operation, retrieving the message.
         * 404 means that message id was not found.
         
     * **DELETE** - Deleting one message.
         * Will remove a message from the system.
         * You only can remove messages that you have sended.
         * You only can remove messages that are in 'scheduled' or 'pending' state.
         * Only will delete a message that are come / belong to this node.
         * 200 is a successful operation. Returning the number of deleted elements.
         * 404 means that this message cannot be found.
         * This operation cannot be undone.
         
     * **PATCH** - Replacing the payload.
         * Will update the payload of a message previously pushed in the global data space.
         * New payload must be in body of the request.
         * Only messages that are in pending or scheduled state can be updated.
         * 200 is a successful operation, returning the message with the new data.
              * Metadata updated
                 * **Scirocco-Update-Time** will be updated with current UTC time.  
         * 404 means that this message not exists.




