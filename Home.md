Welcome to the pentan-net wiki!

~~Pentan-net aims to create a complete, universally usable network stack, released under the Mozilla Public License 2.0.~~

Pentan-net aims to create a network stack - or at least parts of it - , released under the Mozilla Public License 2.0.

### The envisioned Architecture

The architectural goal is to build a Network Stack made from code that is as clean and beautiful as possible. I really want the code to become a piece of art. A notable feature shall be, that (almost) all code that is specific to some protocol packet structure is pulled out into a small, dense source code module, comprising small and terse functions to create or parse packets.

with the TCP/IP logic seperated in such a way, that it can be ported to any other Packet processing framework without touching or reimplementing the TCP/IP core logic.

### Priorities

- Correctness
- Reusability (includes the next point)
- ~~Seperation of Processing Framework and TCP/IP logic~~ not really a priority anymore.
- Speed

### The formerly envisioned Architecture

The architectural goal is to build a DPDK based Network Stack with the TCP/IP logic seperated in such a way, that it can be ported to any other Packet processing framework without touching or reimplementing the TCP/IP core logic.

By comparison:
Current well known TCP/IP stacks, such as lwIP or those of actual Operating Systems (Linux, BSD, Solaris, OS X, Windows NT), couple their IP- and TCP-processing code tightly to their network processing "framework".