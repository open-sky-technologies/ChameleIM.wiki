I am going to be posting a few thoughts on how other messengers have messed up their encryption here and why mine will be even worse – what did I say? **Don’t Use My Application** – but first I want to make this understandable to everyone so I thought I should make a quick and simple introduction to encryption.

Encryption is a way of turning a message into nonsense (‘encrypting’ it) known as the ‘cipher text’. This cipher text can only be turned back into the message (‘decrypted’) by a person with the correct ‘key’.

This can be compared to placing the message in a locked box – only someone with the right key can open the box and view the message.
 
![](https://upload.wikimedia.org/wikipedia/commons/b/ba/Symmetric_encryption.png)
_[CC-BY-SA](https://commons.wikimedia.org/wiki/File:Symmetric_encryption.png)_

There are two different categories of encryption systems. The first is symmetric (pictured above) where the message is encrypted and decrypted with the same key. This is like a box with a lock built in, to lock the box you must have a key that also unlocks it.

The other is asymmetric encryption. With asymmetric encryption the message is encrypted with a ‘public’ key that is available to anyone. The message is then decrypted with a ‘private’ key known only to the person the message is sent to. 

This is often compared to placing a message in a box and then locking the box with a padlock which represents the public key. The box can only be unlocked with the key to the padlock which represents the private key. The public key can not be turned back into the private key or used to decrypt the message.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d8/Asymmetric_encryption_padlock_analogy.svg/1052px-Asymmetric_encryption_padlock_analogy.svg.png) 
_[CC-BY-SA](https://commons.wikimedia.org/wiki/File:Asymmetric_encryption_padlock_analogy.svg)_

So, what is encryption good for? Well it has a number of applications from protecting your bank account details to your passwords but I will be focusing on how it can be used to protect your messages.

In messaging there are two ways of using encryption. These are EIT (Encryption In Transit) and E2EE (End to End Encryption). Under EIT messages are encrypted between your phone and the server where they are decrypted and then encrypted again before being sent on to the recipient.

Now this does protect messages against certain types of hackers and corporate surveillance. However, messages are still readable by the company that made the app and anyone with access to their servers. 

That includes hackers (and these companies [get hacked](https://www.cnet.com/how-to/find-out-if-your-yahoo-account-was-hacked/) – [a lot](https://en.wikipedia.org/wiki/List_of_data_breaches)). It also includes governments (which might target anyone from terrorists to [noisy dog owners](https://www.theguardian.com/world/2016/dec/25/british-councils-used-investigatory-powers-ripa-to-secretly-spy-on-public) to political dissidents depending on how good they are) and government officials ([who often have their own reasons](https://apnews.com/699236946e3140659fff8a2362e16f43/ap-across-us-police-officers-abuse-confidential-databases)).

To protect users against such attacks, messaging apps (such as WhatsApp) have increasingly turned to the second way, E2EE. You might be familiar with it thanks to endless debates about whether citizens have access to it. In E2EE, the encryption is applied between the devices so that not even the company that runs the app can read messages sent between users.

![](https://martin.kleppmann.com/2015/11/end-to-end.png)
_[CC-BY](https://martin.kleppmann.com/2015/11/10/investigatory-powers-bill.html)_****