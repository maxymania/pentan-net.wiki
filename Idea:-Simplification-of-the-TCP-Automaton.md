### Problem

During the lifetime of a TCP connection the connection undergoes a series of state changes as seen in the following state chart:

![TCP State Chart](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f6/Tcp_state_diagram_fixed_new.svg/796px-Tcp_state_diagram_fixed_new.svg.png)

Most TCP/IP stacks seem to implement this model closely. For example, lwIP implements these states directly.
In order to accept a connection, the Server has to do three steps: Allocate a socket, call listen on it, and submit the SYN packet to the socket. The first two steps (creating and preparing the socket) are usually buffered: when you call `listen(fd,backlog)` the backlog parameter defines, how many sockets are created beforehand (usually 5). Well, while it works, it is not very efficient. Another problem is, that an implementation of the state automaton would be very opaque.

### The possible solution

- Dividing the state chart into 4 phases:
 - creating a connection,
 - accepting a connection,
 - closing a connection
 - getting a connection closed from abroad
- Getting rid of unnecessary state changes
 - The ritual creation of a socket in `CLOSED`-state in order to transform it into the `LISTEN`-state

### Example: Accepting a client connection

Lets say, a SYN packet arrives.

Then I would simply create a new socket, that is already in the `SYN_RECEIVED`-state, and then respond with a SYN+ACK packet.

When a ACK packet arrives, the socket state transists to the `ESTABLISHED`-state.

### Example: Creating a connection to a server

First, we will create a new socket, that is already in the `SYN_SENT`-state, and then, we will send a SYN packet.

When a SYN+ACK packet arrives, the socket state transists to the `ESTABLISHED`-state, and we send an ACK packet.

### Example: Active CLOSE

First we will set the socket into the `ACTIVE_CLOSE`-state, and then, we will send a FIN packet. Additionally, we set the CLOSE_FIN- and CLOSE_ACK- fields of the socket to FALSE.

Then, for each packet that comes in, we do:
- If the packet has the ACK-flag being set, we set the CLOSE_ACK-field to true.
- If the packet has the FIN-flag being set, we set the CLOSE_FIN-field to true and send an ACK packet.
- If both, the CLOSE_FIN- and CLOSE_ACK- fields have been set to true, we end the loop and destroy the socket.

