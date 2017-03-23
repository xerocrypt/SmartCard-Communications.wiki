# SmartCard Research

## Cards
* [ACS ACOS3](https://github.com/xerocrypt/SmartCard-Communications/wiki/ACOS3)
* [ZeitControl BasicCard ZC5.4](https://github.com/xerocrypt/SmartCard-Communications/wiki/BasicCard-ZC5.4)


## General Smart Card Programming Utilities
The problem with using Smart Cards is there's no standard processor architecture, and therefore no common programming language (JavaCards are the exception). The researcher must determine the instruction set, memory structure and APDU format in order to make the card perform whatever operations.

[PKCS#15 Tool](https://github.com/xerocrypt/SmartCard-Communications/wiki/PKCS%2315-Tool)

## Microprocessor (Fixed Function) Card Development Kit
![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/basiccard-dev-kit-small.jpg)

* ACS ACOS3 Card
* Gamalto GemPlus Reader

## Programmable Card Development Kit
![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/basiccard-dev-kit-small.jpg)

The second set of kit I acquired was for storage and use of conventional OpenPGP keys, with the SCR3500 reader chosen for portability.
* ZeitControl BasicCard ZC5.4
* Identive SCR3500


## Python
Information on modules and their usage to be added.
Gemalto has released the 'psycard' module.
`import smartcard`


## References
ENGLISH, M. 2014. _Atomic Object. Using an OpenPGP Smartcard with GnuPG_. [WWW]. https://spin.atomicobject.com/2014/02/09/gnupg-openpgp-smartcard/. 20th March 2017.

G10 CODE. 2011. _The OpenPGP Card_. [WWW]. https://www.g10code.com/p-card.html. 20th March 2017.

SMARTCARD FOCUS. 2017. _SCR3500 (CLOUD 2900 R)_. [WWW]. https://www.smartcardfocus.com/shop/ilp/id~385/scr3500-cloud-2900-r-/p/index.shtml. 20th March 2017.

ZEITCONTROL CARDSYSTEMS. 2016. _BasicCard Development Software_. [WWW]. http://www.basiccard.com/instkit.htm. 20th March 2017.