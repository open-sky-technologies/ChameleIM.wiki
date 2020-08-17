**UNFINISHED**

As I explained in [my first blog post](https://github.com/open-sky-technologies/ChameleIM/wiki/Blog:-What-Is-Encryption%3F), there are two different broad categories of encryption - symmetric and asymmetric. (quick recap - with symmetric the sender and recipient have the same key, with asymmetric they have different keys). However, there are multiple different ways to encrypt a message within these categories. These different ways are known as 'primitives'. (they are sometimes also referred to as 'protocols').

Symmetric encryption can not be used by E2EE messengers because the symmetric key could be intercepted as it passed across the central server. It could then be used to intercept all future messages and decrypt them. As a result, asymmetric encryption is used as the public key can not be used to decrypt future messages, only encrypt them.

![](https://upload.wikimedia.org/wikipedia/commons/archive/c/c3/20161108152240%21Alice-bob-eve.jpg)
<br>
_[CC BY-SA](https://commons.wikimedia.org/wiki/File:Alice-bob-eve.jpg) this is a classic cryptography diagram with eve trying to eavesdrop on Alice and Bob's conversation. Yes, cryptographers do think they're so smart._

However, asymmetric encryption is relatively slow preventing it for being used to encrypt images and files quickly. As a result, most E2EE messengers use a symmetric primitive as well. The symmetric key is encrypted with asymmetric encryption preventing the central server from seeing it. The message content is then encrypted with that symmetric key making the encryption much faster. This allows users to get the best of both worlds.

Common Symmetric Primitives
===========================
Data Encryption Standard (DES)
------------------------------
In 1972 the US National Bureau of Standards (now the National Institute of Standards and Technology (NIST)) decided that there was a need for a separate encryption system for sensitive but not classified information. At the same time, the banking industry started to see the need to secure telephone connections which IBM wanted to fulfil.

Instead of creating their own cipher, the US government asked for proposals from the private sector. They eventually selected on a protocol designed by IBM with some assistance from the NSA. Because of the NSA's involvement, the cryptographic community was highly suspicious of the protocol highlighting the sudden reduction in key size and changes in the S-Boxes.

As a result of the changes in the S-Boxes it became common practice to explain how numbers used in cryptographic systems were chosen. It later turned out that the NSA had used secret information to strengthen the S-Boxes as opposed to weakening them. However, it also later made it obvious to cryptography experts when the NSA tried to sneak a back door into Dual_EC_DRBG. (remember this, it'll become important when we discuss Telegram).

The complaints about the key size reduction however just got worse. In 1977 Diffie and Hellman (of Diffie-Hellman encryption, see the asymmetric section) suggested that for $20 million the NSA could build a machine that could 'crack' a DES key in 1 day. Assuming a 10-year life expectancy that means less than $10,000 a key.

To combat this it was suggested to do DES 3 times (Tripple DES) but eventually the US government announced a competition for a new standard, called AES. Although not until DES [had been broken using the computers of a few thousand board kids co-ordinated over the internet](https://smartermsp.com/tech-time-warp-deschall-project-cracks-56-bit-encryption/).

![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/bd/Board300.jpg/572px-Board300.jpg)
<br>
_[CC-BY](https://commons.wikimedia.org/wiki/File:Board300.jpg) a year later the Electronic Frontier Foundation spent $250,000 to create a dedicated cracking computer to demonstrate how easy it would be for a well-resourced government agency (you know the one) to crack DES encryption. They cracked the key in less than 3 days revealing the plaintext to be "It's time for those 128-, 192-, and 256-bit keys."_

Advanced Encryption Standard (AES)
----------------------------------




The most commonly used symmetric encryption primitive is Advanced Encryption Standard (AES). AES was known as Rijndael before it won the AES competition set up by the US government to replace the Data Encryption Standard (DES).

Another 