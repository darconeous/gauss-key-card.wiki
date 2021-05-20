Tesla vehicles currently appear to be rather picky with respect to which cards it will pair with. This page lists cards that have been tested and known to work or known to not work. This page will be updated periodically with additional results.

## Known to Work ##

Card Name/Source | Description
-----------------|------------------------------
J3H145 from [Smartcard Focus](https://www.smartcardfocus.us/shop/ilp/id~844/nxp-j3h145-dual-interface-java-card-144k/p/index.shtml) ([UK](https://www.smartcardfocus.com/shop/ilp/id~879/nxp-j3h145-dual-interface-java-card-144k/p/index.shtml), [ref](https://github.com/darconeous/gauss-key-card/issues/4#issuecomment-845454452)) | JC 3.0.4, GP 2.1.1, 144k EEPROM, DESFire Emulation
J3A040-CL from [Smartcard Focus](https://www.smartcardfocus.us/shop/ilp/id~739/j3a040-cl/p/index.shtml) ([UK](https://www.smartcardfocus.com/shop/ilp/id~760/j3a040-cl/p/index.shtml)) | JC 2.2.2, GP 2.1.1, 40k EEPROM
J3H145-DI from [Almex Ltd.](https://secure.smartcardsource.com/J3H145-DI.html) | JC 3.0.4, GP 2.1.1, 144k EEPROM

If you end up buying a different card from those listed above and it works (or doesn't!) let us know by filing a bug so we can add it to either this list or the list below.

Note that just because you see a card with a similar identifier from a different source *doesn't necessarily mean it will work*! For example, the J3H145, like many other javacard OS instances, can be "prepersonalized" (an irreversible step that sets the operating parameters of the secure element) in such a way that makes it incompatible with the card readers on Tesla vehicles. In those cases the app may install but won't work!

## Known to *NOT* Work ##

These cards have been confirmed to be either unable to load the applet or not pair properly with a vehicle:

Card Name/Source | Problem
-----------------|------------------------------
J3D081 from [Smartcard Focus](https://www.smartcardfocus.us/shop/ilp/id~687/j3d081-80k/p/index.shtml) | FSCI is only 5 (minimum value is 6)
J3E145-M-DI from [Almex Ltd.](https://secure.smartcardsource.com/J3E145-java-smart-card.html) | FSCI is only 5 (minimum value is 6)
[NFC Ring Omni](https://store.nfcring.com/products/omni?variant=30878229987373) | This is a Type-B device ([Tesla requires Type-A](https://github.com/darconeous/gauss-key-card#type-a-vs-type-b)) 😭

## Might possibly work, but unverified ##

Card Name/Source | Problem
-----------------|------------------------------
ACOSJ 40K from [Smartcard Focus](https://www.smartcardfocus.us/shop/ilp/id~763/acosj-dual-interface-java-card-40k/p/index.shtml) | Theoretically should work, but was unable to test. My card is likely busted.
