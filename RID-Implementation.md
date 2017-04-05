# RID API
TBC

# RID Forwarding

RID forwarding differs from that of typical XIDs. HID, SID or CID lookups are based on **exact matching**, and equivalent to searching in an hash table. On the other hand, RID lookups are based on a **longest partial matching** method, as explained in Fig. 2 below. The purpose of this method is to mimic longest (name) prefix matching, using 160 bit arrays built out of Bloom Filters.

<add fig. 2>

## RID Forwarding Tables
Following from the above, RIDs do not use the typical forwarding table implementation of XIA - `XIAXIDRouteTable` - and instead use a specific implementation based on [PATRICIA tries](https://en.wikipedia.org/wiki/Radix_tree), `XIARIDRouteTable`. PATRICIA tries are suitable for this use case, particularly when compared to an hash table:
* Searching for the longest partial match in a hash table is very inefficient, with O(N) time complexity in ALL cases: i.e. we ALWAYS need to pass through all hash table keys to make sure we have the longest match.
* PATRICIA tries organize keys (...)

