### Coding Style guide/Basics

Functions:
```c
int functionName(int arg1,MyStruct* arg2) {
// ...
}
```

Sub-Statements:
```c
// If you have one statement, consider this:
if( someCondition ) doSomeThing();

// If you have multiple statements, consider this:
if( someCondition ) {
//...
}
```

Indentation:

For indentation, use tabs. Use tabs on the beginning of the line only. Elsewhere, use spaces.

Names:
Names such as function names and type names are encouraged to use camelCase naming.
Type names are generally encouraged to begin with an upper case letter.
However, the Pentan-net codebase contains some types that begin with a lower case letter for example the `ppeBuffer` from the pentan-ppe library.
Function names are encouraged to begin with a lower case character. All names, that are relevant to the linker, such as function and `extern` variables should begin with a component prefix.
```c
typedef ... IPV4_PacketInfo;
```


### Coding Style guide/Advanced

Layout matters:

We don't have to compress or to obfuscate our code. For example, If we have a list of assignments, we should let the `=`-Operators be horizontally in line.
```c
// Good:
ihl = info->ihl       =  ( header->versionAndIhl&0xf );
info->dscpAndEcn      =  decBE16( header->dscpAndEcn );
length = info->length =  decBE16( header->totalLength );
info->fragmentId      =  decBE16( header->fragmentId );
fragment              =  decBE16( header->fragmentOffsetFlags );

// Bad:
ihl = info->ihl = (header->versionAndIhl&0xf);
info->dscpAndEcn = decBE16(header->dscpAndEcn);
length = info->length = decBE16(header->totalLength);
info->fragmentId = decBE16(header->fragmentId);
fragment = decBE16(header->fragmentOffsetFlags);
```

Consider spaces:

Some developers/programmers use spaces only if they are necessary to seperate two words. This is a bad practice. Adding spaces limbers up the source code and makes it less severe, and finally, it makes it easier to read.
```c
//Good:
info->payloadLength  =  ( beginHeader + ((length - 5) * 4) + sizeof( IP_header ) ) - endPacket;
if( endHeader > packet->limit ) return ERROR_BUFFER_OVERFLOW;

//Bad:
info->payloadLength=(beginHeader+((length-5)*4)+sizeof(IP_header))-endPacket;
if(endHeader>packet->limit)return ERROR_BUFFER_OVERFLOW;
```

Add Conciese Comments:

Even if the purpose of a line of code seems to be obvious, newcomes, won't understand the code right off.
```c
/*
 * Perform Bounds checking.
 */
if( endPacket > packet->limit ) return ERROR_BUFFER_OVERFLOW;
if( (beginHeader+(headerLength)) > endPacket ) return ERROR_BUFFER_OVERFLOW;
if( headerLength > 15 ) return ERROR_BUFFER_OVERFLOW;
```