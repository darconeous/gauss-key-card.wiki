Tesla vehicles currently appear to be rather picky with respect to which cards it will pair with. This page lists cards that have been tested and known to work or known to not work. This page will be updated periodically with additional results.

## Known to Work ##

Card Name/Source | Description
-----------------|------------------------------
J3A040-CL from [Smartcard Focus](https://www.smartcardfocus.us/shop/ilp/id~739/j3a040-cl/p/index.shtml) | JC 2.2.2, GP 2.1.1, 40k EEPROM

## Known to *NOT* Work ##

It remains somewhat unclear what exactly is preventing the following cards from pairing with the vehicle: Perhaps the vehicle doesn't like cards with short UIDs, or the card isn't responding quickly enough. One thing is clear though: they don't work with the current version of Gauss Key Card.

Card Name/Source | Problem
-----------------|------------------------------
J3D081 from [Smartcard Focus](https://www.smartcardfocus.us/shop/ilp/id~687/j3d081-80k/p/index.shtml) | Does not pair. UID is 7 bytes, but FSCI is only 5 (minimum value is 6)
ACOSJ 40K from [Smartcard Focus](https://www.smartcardfocus.us/shop/ilp/id~763/acosj-dual-interface-java-card-40k/p/index.shtml) | Does not pair. UID is 4 bytes, too short?
J3E145-M-DI from [Almex Ltd.](https://secure.smartcardsource.com/J3E145-java-smart-card.html) | Does not pair.  UID is 4 bytes, too short?
J3H145-DI from [Almex Ltd.](https://secure.smartcardsource.com/J3H145-DI.html) | Does not pair.  UID is 4 bytes, too short?

