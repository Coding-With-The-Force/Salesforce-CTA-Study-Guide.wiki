# Cryptography

### Cryptography Key Terminology

**_Key/Encryption Key_** - An encryption key is an input parameter that controls the output of a cryptographic algorithm to encrypt data. The key is also required to decipher the data. An example of how this works is the following. If our key was to, "write our words using the letter following the original letter in the alphabet" we would end up with something the words "Hi There" equating to  "Ij Uifsf". If we use our key of alphabet character + 1 to decrypt it we can easily figure out that Ij Uifsf = Hi There, but without it, it would be impossible to understand.  

**_Key Management_** - This is literally the process of managing our cryptographic keys. It involves generating, exchanging, storing, using, replacing and destroying keys. It's important to know that Salesforce Shield supports bring your own key (BYOK), which allows a customer to have full control over the encryption keys in their org instead or relying on Salesforce's cloud generated keys.  

**_Initialization Vector_** - The initial value used during the cipher process to encrypt data. This value is somewhat random and it is important because without it you cannot decrypt your first block of cipher text. You can still decrypt subsequent blocks but without the initialization vector it becomes impossible to decrypt the first block of your encrypted data. More info on [decrypting using the initialization vector here](https://www.youtube.com/watch?v=MzCXYpdcBJY&ab_channel=Computerphile). It's important to note that Initialization Vectors are not meant to be kept secret. They need to be known to be able to decrypt the first block of cipher text.

**_Salt_** - The salt is a piece of pseudorandom data that is added to the input data. A salt is primarily used with one-way hashing algorithms. A good example of a salt being used is a system taking a password and adding a salt value to it before hashing the combined text. This makes it more difficult for an attacker to guess the length of the password or whatever value you were encrypting. Since the salt is random each time it's used, there each output would look different so no one could easily guess the portion of the encrypted value that was a salt. Salts are also not meant to be kept secret, they are usually stored in a database somewhere.  

**_Certificate_** - A certificate is an electronic document that contains an encryption key called the public key in addition to data like the issuer, the purpose of the cert and more. The cert is used to prove the authenticity of an entity (such as a server) that owns the private key of the certs public key. A good example of this is how secure https websites work. They register with a certificate authority who digitally signs and produces a cert for the site to store. Now, when a user traverses to the site it presents that cert with the CA's digital signature on it to prove the sites identity. This allows the browser to verify the site is legitimate to prevent man in the middle attacks.  

**_Block Cipher_** - The name given to crypto algorithms that operate on fixed length groups of bits (blocks). 

---


### Algorithms