This page will be updated as I learn more.

**Learn the basics of encryption**
* What makes an effective encryption algorithm?
* How is a key used to encrypt/decrypt a file?
    * [Additive](https://www.slideshare.net/RashmiBurugupalli/basic-encryption-and-decryption) (Add part of the key to each byte, simple but easy to break)
        * Uses modular division to "loop around" to beginning of alphabet when adding exceeds a boundary
    * Polynomial (more difficult to implement but more effective)
    * [Vigenere Cipher](https://www.slideshare.net/RashmiBurugupalli/basic-encryption-and-decryption) The value of a character after encryption is determined by its position in the file/message
    * In some cases a key isn't even needed, usually involves some kind of agreed upon method of deciphering.
* Is a more complicated encryption method better, or is it best to keep it simple?
    * More complex seems to be better (harder to break)