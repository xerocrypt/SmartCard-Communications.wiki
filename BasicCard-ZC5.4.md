![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/images/basiccard-dev-kit-small.jpg)

Manufactured by ZeitControl and also known as the 'BasicCard Professional', this is a programmable type of Smart Card.
* The basic specs are:
* Security: AES OMAC EAX DES
* Type: Processor card
* Protocols: T=0, T=1
* EEPROM: 16KB

Unlike the ACOS3 and other fixed function cards, the BasicCard has a region of storage to enable programmers to load their own programs onto it. Also, ZeitControl has published the BasicCard Development Environment that enables the machine code to be generated from a high-level language.

Programs can be coded in ZC-Basic and compiled into image files to be loaded onto the hardware. A BasicCard Development Environment is required for this - this is available from ZeitControl as a free download. The EEPROM should comfortably accommodate a program with ~2000 lines of code. This is different from the ACOS3, which processes sent from an external source.

When adding a function to the source, the programmer inserts identifiers for that function before the function name. e.g.

`Command &H80 &H10 GetUserName (Name$)`

	`Name$ = UserName$`
`End Command`


Although the function name is '_GetUserName()_', its execution is initiated by sending codes 'H80' and 'H10' to the card's chip.
A program can also return a two-digit code to the reader, to signal an output condition.

Obviously memory and storage usage is important here. We likely need to conserve memory and storage, and therefore data types are important. These are determined by the following characters:
* @ : Byte
* % : Integer
* & : Long
* ^ : Long64
* ! : Single
* # : Double
* $ : String

Although data might be written to the card as program variables, it's possible to use the card simply for the EEPROM storage. e.g.

`Eeprom userName$ = "michael"`

`Eeprom userID% = 101`

The card also has several native cryptographic routines that could be implemented with a simple function call. For example, if we wanted the card to perform AES-256 encryption/decryption, we could use:
`Function AES (Type%, Key$, Block$) As String`

All key lengths are supported: 128, 192, and 256 bits


## Compiling the Program
The COMMANDS.DEF file must be included when compiling, so the Development Environment needs to find it. You might need to click 'Options...' and 'Environment'. In the Registry Variables window, reset the ZCINC parameter to its default, and select the ZCPORT for the card reader.

Right-click 'Terminal Programs' and create a new file here. In the Project Settings, I selected all options for the output files - these should give us more information about the hardware.




Next, right-click on the project directory, and select 'Build All'. You'll get compiler messages showing the data and EEPROM usage.

To execute the program, 

## References
ZEITCONTROL CARDSYSTEMS. 2012. _Professional and MultiApplication BasicCard Datasheet_. [PDF].
http://209.68.36.204/downloads/ProMultiDataSheet.pdf. 21st March 2017.