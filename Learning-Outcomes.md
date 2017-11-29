This page will be updated as I learn more.

**Learn the basics of encryption**
* What makes an effective encryption algorithm?
* How is a key used to encrypt/decrypt a file? 
    * [https://www.slideshare.net/RashmiBurugupalli/basic-encryption-and-decryption](Information found here)
    * Additive
        * Add part of the key to each byte, simple but easy to break
        * Uses modular division to "loop around" to beginning of alphabet when adding exceeds a boundary
    * Polynomial
        * more difficult to implement but more effective
    * Vigenere Cipher
        * The value of a character after encryption is determined by a combination of its position in the file and the character in the same position in the key (looping back to beginning of key after end has been reached)
    * In some cases a key isn't even needed, usually involves some kind of agreed upon method of deciphering. This also results in codes being easier to break.
* Is a more complicated encryption method better, or is it best to keep it simple?
    * More complex seems to be better (harder to break)