# So far...
> - Client can send messages to the server, but the server cannot send messages back to the client
>> - (Proof of this in test 8)

> - We have a network connection array for each network peer, which details all the connections that they have.
> - We have a network player array which is shared over all peers of the network

## So what's happening now?
> - We are sync'ing the mNetworkPlayer arrays over all machines on the network.
> - The mNetworkPlayer items correspond to the server connection IDs, on a 1:1 basis.
> - This means that each player has a Unique ID associated with them.
> - So to send a message from the client to a different client.

>> 1. send it to the server
>> 2. the server then reads the message, and determines which client the message should be sent to
>> 3. the server then sends the message to the correct connection
>> 4. the correct client receives the message