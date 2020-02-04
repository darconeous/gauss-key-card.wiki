Tesla vehicles currently appear to be rather picky with respect to which cards it will pair with. This page lists cards that have been tested and known to work or known to not work. This page will be updated periodically with additional results.

## Known to Work ##

Card Name/Source | Description
-----------------|------------------------------
J3A040-CL from [Smartcard Focus](https://www.smartcardfocus.us/shop/ilp/id~739/j3a040-cl/p/index.shtml) | JC 2.2.2, GP 2.1.1, 40k EEPROM
J3H145-DI from [Almex Ltd.](https://secure.smartcardsource.com/J3H145-DI.html) | JC 3.0.4, GP 2.1.1, 144k EEPROM

## Known to *NOT* Work ##

These cards have been confirmed to be either unable to load the applet or not pair properly with a vehicle:

Card Name/Source | Problem
-----------------|------------------------------
J3D081 from [Smartcard Focus](https://www.smartcardfocus.us/shop/ilp/id~687/j3d081-80k/p/index.shtml) | FSCI is only 5 (minimum value is 6)
J3E145-M-DI from [Almex Ltd.](https://secure.smartcardsource.com/J3E145-java-smart-card.html) | FSCI is only 5 (minimum value is 6)
ACOSJ 40K from [Smartcard Focus](https://www.smartcardfocus.us/shop/ilp/id~763/acosj-dual-interface-java-card-40k/p/index.shtml) | Unable to load app: `LOAD failed: 0x643A`
[NFC Ring Omni](https://store.nfcring.com/products/omni?variant=30878229987373) | This is a Type-B device ([Tesla requires Type-A](https://github.com/darconeous/gauss-key-card#type-a-vs-type-b)) 😭
