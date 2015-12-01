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

### Another, possibly better solution

Doing the Job of implementing TCP, I face the potential problem, that I have to maintain queues of packets for incoming, and outgoing traffic, and each packet needs to have packet header informations (TCP_SegmentInfo) to be assigned.

The possible solution is, to stuff the TCP_SegmentInfo, the packet buffer and linked list properties into one data structure.

```c
/* Conceptional code: */
struct TCP_Segment;
struct TCP_Segment {
	struct TCP_Segment *next; /* The public queue. */
	struct TCP_Segment *nextInternal; /* The internally used queue. */
	TCP_SegmentInfo header;
	ppeBuffer packet;
};
```
