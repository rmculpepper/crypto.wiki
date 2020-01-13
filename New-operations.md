# NaCl / libsodium operations

- crypto_box(my-sk, your-pk, nonce, message), no AAD!: encrypt and authenticate assuming shared public keys
  - sender can decrypt own message
  - does not provide non-repudiation, but does convince recipient that message came from sender
  - recipient must have sender's public key???
  - uses X5519 (?!), XSalsa20-Poly1305 -- check impl!
- sealed_box(your-pk, message), no AAD!: 
  - after sender forgets ephemeral-pk, cannot decrypt message
  - recipient cannot identify sender
  - uses crypto_box with ephemeral pk+sk, deterministic nonce

References
- https://libsodium.gitbook.io/doc/
- https://nacl.cr.yp.to/box.html
- https://cr.yp.to/highspeed/naclcrypto-20090310.pdf

# {EC,DH}IES

DHIES:
```
Given: your-pk, message
(eph-sk, eph-pk) = generate-private-key()
secret = generate-secret(eph-sk, your-pk)
(mac-key, enc-key) = split hash(secret)
ctext = encrypt(enc-key, message)
tag = MAC(mac-key, ctext)
send (eph-pk, ctext, tag)
```
Note: encrypt has no IV/nonce!

References
- http://cseweb.ucsd.edu/~mihir/papers/dhaes.pdf
- https://www.cryptopp.com/wiki/Elliptic_Curve_Integrated_Encryption_Scheme
- https://www.shoup.net/papers/iso-2_1.pdf
- http://digital.csic.es/bitstream/10261/32674/1/Gayoso_A%20Comparison%20of%20the%20Standardized%20Versions%20of%20ECIES.pdf
- https://security.stackexchange.com/questions/98437/how-does-a-public-key-authenticator-work-as-opposed-to-public-key-signatures
