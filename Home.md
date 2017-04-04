# Request IDs (RIDs) in XIA
This wiki describes the design and implementation of a new principal type - Request IDs or RIDs - in the eXpressive Internet Architecture (XIA). It also shows how to get an RID demo up & running in the [GENI infrastructure](http://www.geni.net/).

## Request IDs
Here we briefly describe Request IDs (RIDs) by answering 3 questions: _(1) what are RIDs?_ _(2) why do we need RIDs?_ and _(3) how do RIDs work?_

### What are and why do we need RIDs?
The purpose of RIDs is to allow name-based forwarding (e.g. as in the [NDN](https://named-data.net/) architecture) over a flat-ID architecture like XIA. 

Similarly to Content IDs (CIDs), RIDs allow applications to retrieve the nearest copies of content from the network. However, RIDs allow them to do so **directly from a name** (e.g. a hierarchical name like '/cmu/cs/ghc/9001/temperature/latest') **without the intervention of a name lookup service** (e.g. DNS) nor the overheads it incurs (e.g. extra latency).

### How do RIDs work?

In essence, RIDs are 160 bit [Bloom Filters](https://en.wikipedia.org/wiki/Bloom_filter) (BFs) which encode all prefixes of a hierarchical name. 

![Fig. 1: Encoding of a name into an RID (a); examples of simple RID lookups between a request R and multiple forwarding table entries (b)](https://www.dropbox.com/s/9b9lfvgvsrxwl4s/rid-enc-fwd.png?raw=1)