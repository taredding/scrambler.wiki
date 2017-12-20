This page will be updated as I learn more.

**Learn the syntax of C#**
* The general syntax seems to be almost exactly the same as java
* Some slight differences from java:
    * Certain fields such as array length seem to map the field to a getter while keeping notation that would normally indicate direct access (ie arrayName.Length seems like it gives direct access to the length field but in actuality uses a getter method)
    * Capitalization guidelines are slightly different
        * Use pascal case for public fields
        * Use camel case for parameter names
* Method/class documentation uses xml commented out with '///'
* Exceptions seem to work the same way as java, although some of the exceptions I'm used to are missing such as an equivalent to FileNotFoundException
* If classes across multiple files are under the same namespace, they don't seem to require imports
* Visual Studio Code was ok up until I wanted to create a GUI, but Visual Studio seems to have more features.

**Learn about the .NET framework**
* What exactly is it?
    * A framework created by Microsoft to be used mostly on windows. It allows different languages to "communicate" with each other, a library, and much much more. 
* What makes it unique/useful?
    * It provides a lot of support for programming for Microsoft Windows.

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
* Encryption algorithms aren't really hidden for the public, the secret is to make an encryption algorithm that, even when known, isn't crackable faster than brute forcing every key possibility

**Unexpected learning outcomes**
* .txt files have data about encoding that determine what character set should be used
    * While testing, I output a .txt file containing only the ascii table backwards. I was surprised to find notepad displaying these bytes as some kind of Asian character set
* Using "touch" command in a command line not only makes it seem like a file was just edited, it also creates the file if it doesn't exist
    * Found this out making a .gitignore file from command line