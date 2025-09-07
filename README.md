# vycache

## Introduction 

vycache aims to be a caching solution for remote (or just slower stored) data. 

In this text i use present tense like if it would be finished, but it is not.

vycache is a a binary format for storing the cache in a continuous byte slice, so it can be 
used in memory, disk file, partition, etc..

The cache can stores data in paths from multiple sources. Each path from a source refers to a data, 
like in a file system, the web, or any other tree structure. One path refers to one data.

Diffrent sources can have different paths and different inner structures of stored data.

The data has chunks stored. Each chunk can have different size, location and timestamp. 
Chunks can overlap in location, but only if they differ in timestamp.

## Syntax

In this document i will use the following syntax:

Decimal numbers: like usual (1, 2, -10, 2000, ...)
Hexadecimal numbers: with $ ($0, $cace, ...)
Offset of bytes in block or payload: & (&0, &1..4, &$0a-$0f, ...)

Types:

Integer types: little endian int (u8, u32, u64...) 
Timestamp: *T* (u64 number of seconds since 1970 UTC)
Block reference: *R* (u64 reference to a block in the cache)
Last index: *L* index of last byte of a block (2^BlockShift-1)

## Binary structure

The vycache format uses only int data in little-endian format. They can be u8, u32, or u64.

For time storage it uses unix timestamp of seconds, represented in u64.

For block references it uses u64. The reference value 0 means null, no data.

### Blocks 

A vycache is built up of blocks. The block size is the same for all sources. 
It normally does not change after creation. It is a power of 2, between 256 (2^8) and 4294967296 (2^32). 
The recommended block size would fit the storage block size, usually 4096.

A block can be an object block or a data block. An object block is a brick of the vycache structure, usually 
refers to other blocks. A data block is used for the data storage, and must be referenced by an object block 
to be available.

### Object blocks

Object blocks start with the two bytes *magic*

&0: $CA
$1: $CE

This makes it easier to recognize them and fix errors.

&2: Reserved, must be 0.

&3: *Mode*: The block mode. One of the follwing:

&3: 1: Small block: The block contains data which fits in the block size.
&4: *Used*: u32 Number of payload bytes used
&8: *Payload*: Used bytes of payload data

&3: 2: Table block: The payload data is built up from parts.
&4: *NumParts*: u32 Number of parts in this block
&8: *PartSize*: u64 size of payload of each part in the table (but the last)
&16: *Parts*: NumEntries*R References to parts. Any part can refer to any mode blocks if PartSize fits.

&3: 3: Chained block: The block can be continued with other chained blocks.
&4: *Used*: u32 Number of payload bytes used in the block
&8: *Prev*: R to previous block in chain. Can be 0.
&16: *Next*: R to the next block in chain. Can be 0.
&23: *Payload*: Used bytes of payload data

&3: 4: Continuous block: Payload data is in continuous data blocks.
&4: *Used*: u32 Number of payload bytes in this block. Can be 0 which means all data is in data blocks.
&8: *Data*: R to first data block
&16: *Size*: u64 number of bytes of payload in data blocks
&24: *Payload*: Used bytes of payload data. The rest of the data is in Data

### Block types

The first byte of the payload of an object block tells the block type:

##### Master block (1)

It must be a small block, so a vycache file always starts with 0xCACE0101. 
Contains information about the whole cache:

&0: 1
&1: *Version*: u8. Must be 1.
&2: *BlockShift*: u8. 2^BlockShift is the number of bytes used by any of the blocks in the cache.
&3..7: Reserved. Must be 0.
&8: *Sources*: R to Sources block
&16: *MasterCopy*: R to MasterCopy block which can be anywhere in the file and has the same data as this (This field can be different).

#### Sources block (2)

Contains information about the sources in the cache.

&1: 2
&4: *NumSources*: u32 Number of sources in the cache
&8: *Strings*: R to Strings block
&16: *Items*: NumSources number of R to Source block

#### Strings block (3)

Strings are used for data paths and other Source info. They are stored in parts, with each part linked to the previous ones. 
As a result a string can be represented as an u64, and can be found quickly. The Sources block and each of the sources use 
different Strings database.

&0:







