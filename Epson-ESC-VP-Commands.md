***This is based on an Epson L2000U Commands but many are cross compatible***  
***For full list of commands follow this link [Epson Support Page](https://epson.com/Support/wa00573)***


# Telnet Device Setup 
* Port - `3629`
* Connect - `Every Send`
* Connection Message
  * ASCII Command - `ESC/VP.net`
  * Hex Command - `\x45\x53\x43\x2F\x56\x50\x2E\x6E\x65\x74\x10\x03\x00\x00\x00\x00` 

## Commands
### Fade In Commands
* Fade In 0
  * ASCII Command - `FADEIN 0`
  * Hex Command - `\x46\x41\x44\x45\x49\x4E\\x20\x30\13`
* Fade In 0.5
  * ASCII Command - `FADEIN 15`
  * Hex Command - `\x46\x41\x44\x45\x49\x4E\\x20\x31\x35\13`
* Fade In 2
  * ASCII Command - `FADEIN 40`
  * Hex Command - `\x46\x41\x44\x45\x49\x4E\\x20\x34\x30\13`

### Fade Out Commands
* Fade Out 0
  * ASCII Command - `FADEOUT 0`
  * Hex Command - `\x46\x41\x44\x45\x4f\x55\x54\\x20\x30\13`
* Fade Out 0.5
  * ASCII Command - `FADEOUT 15`
  * Hex Command - `\x46\x41\x44\x45\x4f\x55\x54\\x20\x31\x35\13`
* Fade Out 2
  * ASCII Command - `FADEOUT 40`
  * Hex Command - `\x46\x41\x44\x45\x4f\x55\x54\\x20\x34\x30\13`

### Luminance
* Luminance Normal
  * ASCII Command - `LUMINANCE 00`
  * Hex Command - `\x4C\x55\x4D\x49\x4E\x41\x4E\x43\x45\x20\x30\x30\13`
* Luminance Eco
  * ASCII Command - `LUMINANCE 01`
  * Hex Command - `\x4C\x55\x4D\x49\x4E\x41\x4E\x43\x45\x20\x30\x31\13`


# Documentation
[ASCII to Hex Converter](https://www.rapidtables.com/convert/number/ascii-to-hex.html)