**0x01 - Variable Length String**
* 16-bit int length followed by string

**0x02 - 32-bit integer**

**0x03 - SID**
 * 128-bit integer used to define user's session on xfire

**0x04 - List**
 * First byte indicates attribute type of list
 * Next two bytes indicate number of items

**0x05 - String Keyed Map**
 * First byte indicates number of items
 * Next byte indicates string length
 * Next byte indicates type

**0x06 - "DID" Value**
 * Seems to be 0x15 in length
 * Used as a "DID" (Unknown atm) or a Chat ID in Chat Rooms

**0x08 - Boolean**

**0x09 - Integer Keyed Map**
 * First byte indicates number of entries
 * Each entry has an 8-bit key, type and contents