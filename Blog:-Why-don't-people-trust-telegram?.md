**UNFINISHED**

Telegram proudly markets itself on its security and privacy features. So why is it that Signal carries endorsements from Edward Snowden to Bruce Schnider (a prominent cryptography expert) while Telegram has no such endorsement and recently found its way on to the receiving end of [a Twitter thread from Edward Snowden](https://twitter.com/Snowden/status/947190333540061185])? The answer is largely three categories: MTProto and their approach to cryptography, lack of universal End to End Encryption, and general transparency problems.

MTProto
=======
_or why, when establishing a cryptography app, you should listen to cryptography experts_

Telegram's encryption system is known as MTProto. This was designed by Telegram's founder (Pavel Durov)'s brother. 

As I explained in [my first post](https://github.com/open-sky-technologies/ChameleIM/wiki/Blog:-What-Is-Encryption%3F) there are two types of encryption - symmetric and asymmetric. What I failed to explain was that most apps use both - they encrypt the message with symmetric encryption (which is faster) and then encrypt the symmetric key with asymmetric encryption. Generally, the easiest bit of designing any encrypted End to End Messenger is the symmetric encryption (most mishaps happen with the transfer of asymmetric keys but that is a story for another day).

The other thing that I failed to mention is that encryption protocols are supposed to be boring. By which I mean you should choose the most widely used techniques which are as a result the most well tested and understood ones.

**MTProto is interesting and not in a good way.** Many of the choices made in MTProto are weird