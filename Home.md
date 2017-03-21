# SmartCard Research

![](https://xerocrypt.github.io/articles/images/CardReaderKit.jpg)

Cards:
* [https://github.com/xerocrypt/SmartCard-Communications/wiki/ACOS3](ACS ACOS3)
* [ZeitControl BasicCard ZC5.4](https://github.com/xerocrypt/SmartCard-Communications/wiki/BasicCard-ZC5.4)

## ACOS3 Smart Card
The ACOS3 card has 32KB of EEPROM, and initially it seemed ideal for my project. As it turns out, the card functions more as a storage medium with native functionality limited to read/write operations. These operations are performed by sending machine code instructions known as Application Protocol Data Units (APDUs) to the card.

For example, the following command:
`WRITE: 11 BYTES TO 00 3Ah: HELLO WORLD`

Would be sent to the card as:
`91 00 3A 48 65 6C 6C 6F 20 57 6F 72 6C 64`

So using the ACOS card would likely require the development of a custom application with its own hardware drivers. However, it's just about possible to script a series of actions using the g(scriptor) application, which is available for Linux.


## OpenPGP Cryptographic Key Storage
The second set of kit I acquired was for storage and use of conventional OpenPGP keys, with the SCR3500 reader chosen for portability.
* ZeitControl BasicCard ZC5.4
* Identive SCR3500


## BasicCard ZC5.4 Smart Card
Has 16KB EEPROM and limited processor functions. The card is programmable and customisable to some degree, using the ZeitControl BasicCard development software.
This seems more promising for the storage and use of OpenPGP keys, though I've yet to test this.

The wiki page for this card is [here...](https://github.com/xerocrypt/SmartCard-Communications/wiki/BasicCard-ZC5.4)


## PKCS #15 Tool (Linux)
`$pkcs15-tool --list-applications` [List supported applications]

`$pkcs15-tool --list-keys` [List private keys]

`$pkcs15-tool --list-public-keys` [List public keys]

`$pkcs15-tool --change-pin` [Change card PIN]

`$pkcs15-tool --list-data-objects` [List all data objects]

`$pkcs15-tool --dump` [Dump all data objects]


## Python
Information on modules and their usage to be added.
Gemalto has released the 'psycard' module.
`import smartcard`


## References
ENGLISH, M. 2014. _Atomic Object. Using an OpenPGP Smartcard with GnuPG_. [WWW]. https://spin.atomicobject.com/2014/02/09/gnupg-openpgp-smartcard/. 20th March 2017.

G10 CODE. 2011. _The OpenPGP Card_. [WWW]. https://www.g10code.com/p-card.html. 20th March 2017.

SMARTCARD FOCUS. 2017. _SCR3500 (CLOUD 2900 R)_. [WWW]. https://www.smartcardfocus.com/shop/ilp/id~385/scr3500-cloud-2900-r-/p/index.shtml. 20th March 2017.

ZEITCONTROL CARDSYSTEMS. 2016. _BasicCard Development Software_. [WWW]. http://www.basiccard.com/instkit.htm. 20th March 2017.