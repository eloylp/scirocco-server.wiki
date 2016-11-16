
## Scirocco custom HTTP headers

This headers are the metadata of the message and HTTP body will be the message payload. Very Obvious and respectful.
The majority of the scirocco headers represent the metadata that is stored in mongo around the message payload.

 * Scirocco-Node-Source         
    * Identifies what node make the request. Setted and fixed on client instantiation.
 * Scirocco-Node-Destination    
    * The node who will receive this message.
 * Scirocco-Id                  
    * The id of the actual message.
 * Scirocco-Tries               
    * Incremental integer on each pull operation.
 * Scirocco-Topic               
    * For the future persistent multicast publish and subscribe model .
 * Scirocco-Status              
    * Status of the message, options are 'scheduled', 'pending', 'processing', 'processed'
 * Scirocco-Update-Time
    * The last update date in message.
 * Scirocco-Created-Time
    * Message creation time.
 * Scirocco-Scheduled-Time
    * The date that message will be available to consumers.
 * Scirocco-Processing-Time
    * The date that message has been pulled.
 * Scirocco-Processed-Time
    * The date that message was confirmed
 * Scirocco-Error-Time
    * Stablished by consumer, a message could be returned to queue.


**Some headers are always needed.**

 * Authorization - The master token of the server.
 * Content-Type
 * Scirocco-Node-Source - Your hexadecimal node id (in future will be mongo Object id.)

## Endpoints

 *  **/messageQueue**
    * **GET** Retrieving messages from global dataspace.
        * 200 The operation will retrieve a message emited to your node in FIFO fashion, also it will be marked as 'processing' and processing time will be updated.
        * 201 The server has no messages pending.
        * If two consumers owns the same node source id , they will fall in race condition consuming messages.
        * If you have pushed a binary file, it will be stored as binary but you will get a base64 representation getting it.
    * **POST** Submiting messages to global data space.
        * Message payload must be pushed in request body.
        * You can post messages in 'pending' and 'scheduled' state.
        * You need to specify a destination node id.
        * If you push a message in schedule state it is mandatory that you specify the schedule time.
            * Schedule time must be in UTC.
            * Schedule time must be in future.
        * Optionally you can specify the payload-type header. If not setted, Content-Type header value will be copied. This header is destinated to tell the consumer how to handle the message payload.50 chars max.
        * 200 The message was ushed succesfully. It will return the pushed message as stored with updated metadata by server.
        * 400 If some of the validation rules fails. It will show you what fields are wrong.
        * 413 If the payload exceeds the maximum payload setting.

 *  **/messageQueue/:message_id/ack**
     *  **PATCH**  Confirming messages in global data space.
         * You only can confirm a message that is in 'processing' state.
         * 200 if operation succeed.
         * 404 If that message cannot be found. It could be in different state than 'processing'.
 * **/messages**
     * **GET**
         * Will return messages to/from this node ordered by creation time. Its limited by a config param.
         * You can limit the results adding a querystring parameter 'limit'.For example, /messages?limit=10 .
         * 204 if no message present to/from this node.
     * **DELETE**
         * Will remove all message from / to this node. Its a hard reset of the actual node.
         * 200 if succesfull.
         * This operation cannot be undone
 * **/messages/:message_id**
     * **GET**
         * Will retrieve a message of the global data space without modifying it.
         * Only can inspect message that are come to / belong to this node.
         * 200 means a sucessful operation, retrieving the message.
         * 404 means that message id was not found.
     * **DELETE**
         * Will remove a message from the system.
         * Only will delete a message that are come / belong to this node.
         * 200 is a succeful operation
         * 404 means that this message cannot be found to delete.
         * This operation cannot be undone.
     * **PATCH**
         * Will update the payload of a message previoualy pushed in the global data space setting the new payload in body of the request.
         * Only messages that are in pending or scheduled state can be updated.
         * 200 is a succesful operation
         * 404 means that this message not exists.




