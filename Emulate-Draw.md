#Emulate Draw

The emulated draw is called after the [[shuffle]]. Two [[maps|map]] are required, as a result of the possibility of duplicates. 

The first map contains the desired ordering. In order to emulate a hand, the map must be traversed sequentially, starting from the front, and working towards the back. If the card following the current element is smaller, they swap positions. This must be done twice to emulate a hand of 3 cards. It may be possible to do both traversals in parallel and thus reduce the traversal time by almost half. (two swaps must occur before the second pass can continue).

The second map contains values to find and replace after a particular value has been found. This way duplicate cards won't seek to be in the same location. The desired order number for duplicates is the lowest order number. The second map would hold the desired second order number at the index of the first, so it can be fetched and replace all following entries. If no new mapping exists, the second map would hold an invalid value, to signify that there is no mapping. To illustrate, an example:

    Cards with IDs (the IDs are in the order they wish to be ordered in, for convenience):
    1 2 3 4 2 8 6 7 2
    Map:
    - 5 - - 9 - - - -

    
