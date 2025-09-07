# vycache

## Introduction 

vycache aims to be a caching solution for remote (or just slower stored) data. 

In this text i use present tense like if it would be finished, but it is not.

vycache is a a binary format for storing the cache in a continuous byte slice, so it can be 
used in memory, disk file, partition, etc..

The cache can stores data in paths from multiple sources. Each path from a source refers to a data, 
like in a file system, the web, or any other tree structure. One path refers to one data.

Diffrent sources can have different paths and different inner structures of stored data.

The cache use linux timestamps as times of data, represented in uint64.

The data has chunks stored. Each chunk can have different size, location and timestamp. 
Chunks can overlap in location, but only if they differ in timestamp.

## Binary structure

### Blocks 

A vycache is built up of blocks. The block size is the same for all sources. 
It normally does not change after creation. It is an exponent of 2, between 256 and 

