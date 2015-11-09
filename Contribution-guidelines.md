- [Code style guidelines](Code-style-guidelines)

### Protocol Headers

In C, the compiler usually aligns the Fields for performance reason. However, this destroys the ability to encode/decode Packed datastructures such as network packet headers properly. This is usually mitigated using the `__attribute__((__packed__))` directive in the GCC. However, this limits the portability of the code.
Instead, we use macros in order to abstract the possible compiler-differences away. Instead of using `struct`, the structure is wrapped into `net_struct_begin` and a `net_struct_end` pseudo-keyword macros.

```c
#include <ppe/packing.h>

typedef net_struct_begin{
	/*
	 * Fields Here.
	 */
} net_struct_end XyzPacketHeader;
```

### Endianess swapping

On some platforms such as 386 or AMD64, the network byte order differs from the host byte order. Conversion takes place through the encBE*XX*() and decBE*XX*() macros. These are defined in the header `<ppe/endianess.h>`.
```c
#include <ppe/endianess.h>

uint16_t network16;
uint32_t network32;

// Decode integers from network byte order ...
uint16_t host16 = decBE16( network16 );
uint32_t host32 = decBE32( network32 );

// ... and encode them back!
network16 = encBE16( host16 );
network32 = encBE32( host32 );
```
