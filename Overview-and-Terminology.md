As referenced in the homepage, we are modeling our approach off of [Intel Lab's virtual objects](https://www.usenix.org/conference/hotstorage19/presentation/adams)

The original intent of this work was to enable near data processing on block storage. The challenge its specifically addressing is that programs and users operate on objects and files as concepts, but lower level storage only works on blocks, leading to a disconnect and challenging interface issues.

The virtual object concept bypasses this by using common operating systems calls to convert objects and files into block extents that can be understood by lower level storage, such as block servers and devices. Additionally it includes fields for detailing operations and arguments to be done by the storage target.

The rest of this page provides high level terminology and discussion used in the rest of this project.

**Compute Descriptor**

This is the logical structure that encompasses

* one or more input or output _virtual objects_ 
* an operations code (or **opcode**) that tells the target what function it will be running
* arguments to be handed to the opcode specified function that will be called

**Virtual Object**

A virtual object is a list of one or more block extents describing the logical block addresses and byte ranges that represent file or objects on a block based storage device or server. 

**Extent**

An extent is a range of contiguous block (or byte) addresses. For example, a file foo.txt of length 2048 may be comprised of two extents each containing two 512 byte blocks. As an example

Virtual Object 0:
* Extent 0: <lba:5> len: 2
* Extent 1: <lba:23> len: 2