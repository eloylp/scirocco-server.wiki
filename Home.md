# Welcome to the Scirocco-Server wiki!

Scirocco its a data distribution service (near real-time) over the HTTP protocol. It can act as data bus and gateway. Its a way to centralize and simplify inter service communications (ISC) as well as IoT communications.

At the moment its a Restful webservice that serves messages to nodes (src-dst) in a FIFO queue fashion , all of this making pull and push operations with http requests.

In Next step the project needs to merge actual functionality with WebSockets.

This project loves the HTTP protocol. We know that websockets will resolve the real-time hungry projects problem. But we need to preserve the traditional Rest way. This is because not all devices , services or processes can or needs to bring up a WebSocket connection.

We will make them work together.

## Key features

 * Inter service communications
 * IoT communications
 * Monitoring
 * Simplicity
 * Web technologies, most of them are defacto development standards.
 * HTTP as transport envelope. Survive in deep packet inspections.
 * Client - server achitecture, dont worry about typical network barriers like NAT.
