# RID API
TBC

# RID Forwarding (or 'per-hop processing')

RID forwarding differs from that of typical XIDs. HID, SID or CID lookups are based on **exact matching**, and equivalent to searching in an hash table. On the other hand, RID lookups are based on a **longest partial matching** method, as explained in Fig. 2 below. The purpose of this method is to mimic longest (name) prefix matching, using 160 bit arrays built out of Bloom Filters.

![Fig. 1: Encoding of a name into an RID (a); examples of simple RID lookups between a request R and multiple forwarding table entries (b)](https://www.dropbox.com/s/9b9lfvgvsrxwl4s/rid-enc-fwd.png?raw=1)

## RID Forwarding Tables
Following from the above, RIDs do not use the typical forwarding table implementation of XIA - `XIAXIDRouteTable` - and instead use a specific implementation based on [PATRICIA tries](https://en.wikipedia.org/wiki/Radix_tree), `XIARIDRouteTable`. 

