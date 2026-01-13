Note, this may be unstable for a bit as we prototype and sketch things out.

The intent is that regardless of language/client this is the common format for communication.

**Overall structure**

Maximum descriptor size 64 KiB (65536 bytes)

Descriptor Length (bytes) | operations string length |operations string | Number of Args | Args | NR of Input Objects | Virt Objs | Nr of Output Objects | Virt Objs

**_Descriptor Length_**

64 bit integer describing total length of the compute descriptor and internal components

**_operations string length_**

64 bit integer, describes length of operations string.

**_Operations string_**

string naming the function or operation to be called

_**Number of Args**_

64 Bit integer, total number of arguments

_**Arguments**__

Arguments are themselves packed structures, comprised of a 

* leading 64 bit integer describing the length in bytes 
* variable length binary field.

__**NR Input/Output Objects**__

64 bit integer, describing the number of virtual objects expected in each respective field

__**Virtual Objects**__

Each virtual object is comprised of a 
* 64 bit integer for flags, right now only the first bit is used to identify if it is an input or output object (1 for output, 0 for input)
* 64 bit integer detailing the extent block size (could theoretically be set to 1 meaning the extents are actually byte ranges)
* 64 bit integer describing the total virtual object size, which may be less than or equal to the total amount of space specified within the extents.
* 64 bit integer describing the number of extents within the virtual object

A virtual object may have 1 or more extents. Each _extent_ is comprised of 

* A 64 bit integer the start address of the extent
* A 64 bit integer for the number of blocks the extent covers









