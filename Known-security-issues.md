* RSA is low performance and insecure. Currently effectively using ECB on a per-character basis resulting in something **as secure as a Freemason's Cipher**, should bundle characters and use something more like CBC.
* An external tool is needed to hide the user's IP address such as a VPN or an Overlay Network like Tor.
* An external tool is needed to remove metadata from images.
* Images not properly verified.
* A timing attack would allow the central server to keep track of conversations. This could be fixed by generating and registering public keys in the background.
* Connection is HTTP not HTTPS.
* Basic Authentication is used. Digest authentication may be preferable.