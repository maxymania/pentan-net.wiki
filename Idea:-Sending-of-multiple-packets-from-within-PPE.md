### Problem

Those components of PPE, that define the logic of a protocol have to send network packets in response of incoming packets, timeouts and/or application-level events (such as closing a connection).

This must be done using a function, that takes an input packet as parameter and return an output packet as result.

```c
int ppe_tcpPcb_input(
	TCP_ProtocolControlBlock* tsa,
	int cmd,
	ppeBuffer *packet,
	TCP_SegmentInfo *input,
	TCP_SegmentInfo *output
);
```

However, in some events, the protocol requires two packets to be sent in sequence.

### The possible solution

Way 1: After calling the function with input, call it multiple times without input, in order to pull all packets, that have to be sent.

Way 2: Create two seperate functions, one for pushing input, and one for pulling output.
