# PKCS 8

- https://tools.ietf.org/html/rfc5958 (updates pkcs8)


# EdDSA

References:
- https://tools.ietf.org/html/draft-ietf-curdle-pkix-10

generated with openssl 1.1.1pre7:

    openssl genpkey -algorithm ED25519 -outform DER -out key.der
    openssl pkey -inform DER -in key.der -pubout -outform DER -out pub.der

The `AlgorithmIdentifier` consists of OID `1.3.101.112` with *no parameters* (?!).

The private key file does not contain the public key.

----
# Misc References
- https://tools.ietf.org/html/rfc5915
- https://tools.ietf.org/html/draft-josefsson-pkix-eddsa-04 (dead?)
- https://www.davidb.org/post/key-formats/
- https://tools.ietf.org/html/rfc8032 (EdDSA)
- https://github.com/briansmith/ring/issues/224 (what to do about eddsa?)
