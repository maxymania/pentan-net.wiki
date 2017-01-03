### The original TCP state chart

![TCP State Chart](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f6/Tcp_state_diagram_fixed_new.svg/796px-Tcp_state_diagram_fixed_new.svg.png)

### The Bit-State

Instead of implementing an abstract State-Chart:
* Implement an algorithm closer to the machine
* Use an integer to record all appearing TCP-flags.
* Let the recorded Flags be part of the State.

```c
struct tcp_automaton{
    /* Other fields... */
    short bit_state;
    /* Other fields... */
};

enum tcp_bitstate{
    TB_STATE_MASK = 0xF000,
    TB_STATE_INVALID = 0,
    TB_STATE_CONNECT = 0x1000,
    TB_STATE_ACCEPT = 0x2000,
    TB_STATE_ESTABLISHED = 0x3000,
    TB_STATE_CLOSING = 0x4000,
    TB_STATE_CLOSING_NOFIN = 0x5000,
    
    TB_CONTROL_BITS = 0x0FFF, /* There are 9 TCP control-bits right now, + 3 reserved. */
};
```

#### Applying a Packet.

```c
/* This function Records. */
static inline
void apply_packet(iphdr_t *iph,struct tcp_automaton *aut){
    aut->bit_state |= (ntohs(iph->flags)&TB_CONTROL_BITS);
}

static inline
void packet_input(pkt_t pkt,struct tcp_automaton *aut, ...){
    /* Get IP header. */
    iphdr_t *iph = pkt_get_iphdr(pkt);
    
    /* Apply the packet flags to the current state. */
    apply_packet(iph,aut);
    
    /* State Automaton Transitions... */
}

```


#### The TCP connect process:

```c
constexpr TCP_SYNACK = TCP_SYN|TCP_ACK;
/* ... */
RESTART:
switch((aut->bit_state)&TB_STATE_MASK) {
    /* ...Other cases... */
    case TB_STATE_CONNECT:
    	switch((aut->bit_state)&TCP_SYNACK){
        case TCP_SYN:
            aut->bit_state = TB_STATE_ACCEPT | ((aut->bit_state)&TB_CONTROL_BITS);
            
            /* Answer With SYN+ACK */
            tcp_send_flags(TCP_SYN|TCP_ACK,...);
            
            /* Restart the switch (or jump to case TB_STATE_ACCEPT) */
            goto RESTART;
        case TCP_SYNACK:
            
            /* On SYN+ACK, Set the state to ESTABLISHED. */
            aut->bit_state = TB_STATE_ESTABLISHED;
        }
        break;
    /* ...Other cases... */
}
```

#### The TCP accept process:

```c
/* ... */
RESTART:
switch((aut->bit_state)&TB_STATE_MASK) {
    /* ...Other cases... */
    case TB_STATE_ACCEPT:
        /* On ACK, Set the state to ESTABLISHED. */
        if((aut->bit_state)&TCP_ACK)
            aut->bit_state = TB_STATE_ESTABLISHED;
        break;
    /* ...Other cases... */
}
```

#### The TCP close process:

```c
constexpr TCP_FINACK = TCP_FIN|TCP_ACK;
/* ... */
RESTART:
switch((aut->bit_state)&TB_STATE_MASK) {
    /* ...Other cases... */
    case TB_STATE_ESTABLISHED:
        if((aut->bit_state)&TCP_FIN){
            aut->bit_state = TB_STATE_CLOSING;
            apply_packet(iph,aut);
            tcp_send_flags(TCP_ACK,...);
            goto RESTART;
        }
        break;
    case TB_STATE_CLOSING_NOFIN:
        if((aut->bit_state)&TCP_FIN){
            aut->bit_state = TB_STATE_CLOSING | ((aut->bit_state)&TB_CONTROL_BITS);
            tcp_send_flags(TCP_ACK,...);
            goto RESTART;
        }
        break;
    case TB_STATE_CLOSING:
        if(((aut->bit_state)&TCP_FINACK)==TCP_FINACK){
            aut->bit_state = TB_STATE_INVALID;
        }
        break;
    /* ...Other cases... */
}
```
As the reader might have noticed, not only share Active and Passive close a common state but also, **sending a FIN-packet** is not part of the state automaton. Instead, this job is performed from outside the state automaton.
