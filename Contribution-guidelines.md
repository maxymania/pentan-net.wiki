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

