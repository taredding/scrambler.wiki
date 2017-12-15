This page will be updated as I learn more.

**Learn the basics of encryption**
* How is a key used to encrypt/decrypt a file? 
    * [Information found here](https://www.slideshare.net/RashmiBurugupalli/basic-encryption-and-decryption)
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

**Unexpected learning outcomes**
* .txt files have data about encoding that determine what character set should be used
    * While testing, I output a .txt file containing only the ascii table backwards. I was surprised to find notepad displaying these bytes as some kind of Asian character set
* Using "touch" command in a command line not only makes it seem like a file was just edited, it also creates the file if it doesn't exist
    * Found this out making a .gitignore file from command line