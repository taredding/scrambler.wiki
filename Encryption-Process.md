Until this project in finished, this page should be considered a plan that will be implemented later.
 
1. A substitution table is generated with the Additive method, using a value derived from the key. 
2. Each byte of the input file is replaced with the byte in the substitution table.
3. The Vigenere Cipher is used on the bytes in the file, using the user's key.
4. A Vigenere Cipher-like process is used on the bytes. Instead of the additive method, bits are rotated based on position in the key, and the key is used in a different order than before.
6. The process repeats itself 10 times.