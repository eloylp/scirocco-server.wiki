
## Scirocco custom HTTP headers

 * Scirocco-Node-Source         
   **Identifies what node make the request. Setted and fixed on client instantiation.
 * Scirocco-Node-Destination    - The node who will receive this message.
 * Scirocco-Id                  - The id of the actual message.
 * Scirocco-Tries               - Incremental integer on each pull operation.
 * Scirocco-Topic               - For the future persistent multicast publish and subscribe model .
 * Scirocco-Status              - Status of the message, options are 'scheduled', 'pending', 'processing', 'processed'
 * Scirocco-Update-Time
 * Scirocco-Created-Time
 * Scirocco-Scheduled-Time
 * Scirocco-Processing-Time
 * Scirocco-Processed-Time
 * Scirocco-Error-Time


Some headers are always needed.

 * Authorization - The master token of the server.
 * Scirocco-Node-Source - Your hexadecimal node id (in future will be mongo Object id.)

## /messageQueue



