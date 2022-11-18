### Description
A `NetServer` is like a Network Server wich can send and recieve packets from a `NetClient`


***


### Examples
### 1. This example shows how you can create a NetServer, send packets and recieve packets using channels.
### Creates a new NetServer instance.
`NetServer server = new NetServer();`
### Starts the server on the given port.
`server.start(25565);`
### Creates a new channel.
`NetChannel channel = server.createChannel(<channel id (optional)>);`