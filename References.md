# Libraries
- [OpenSSL/libcrypto](https://www.openssl.org/docs/manmaster/man3/)
- [Nettle](https://www.lysator.liu.se/~nisse/nettle/nettle.html)
- [GCrypt](https://www.gnupg.org/documentation/manuals/gcrypt/)
- [Sodium](https://download.libsodium.org/doc/) - also [github page](https://github.com/jedisct1/libsodium)
- [Botan](https://botan.randombit.net/manual/contents.html)

# Digests

[Cryptographic hash functions](https://en.wikipedia.org/wiki/Cryptographic_hash_function)
- [SHA-1](https://en.wikipedia.org/wiki/SHA-1)
- [SHA-2](https://en.wikipedia.org/wiki/SHA-2)
  - nice table with output size, block size, internal state size for MD5, SHA-0, SHA-1, SHA-2, and SHA-3
- [SHA-3 (Keccak)](https://en.wikipedia.org/wiki/SHA-3)
  - SHAKE128 and SHAKE256 are XOFs
- [BLAKE, BLAKE2](https://en.wikipedia.org/wiki/BLAKE_(hash_function))
  - BLAKE2X is XOF (extensible-output function)
- old
  - [RIPEMD](https://en.wikipedia.org/wiki/RIPEMD)
  - [GOST](https://en.wikipedia.org/wiki/GOST_(hash_function))

# MACs

[Message authentication codes](https://en.wikipedia.org/wiki/Message_authentication_code)
- [HMAC](https://en.wikipedia.org/wiki/Hash-based_message_authentication_code) - 
  [RFC 2104](https://tools.ietf.org/html/rfc2104)
- [Poly1305](https://en.wikipedia.org/wiki/Poly1305) -
  [RFC 7539](https://tools.ietf.org/html/rfc7539)
- [OMAC/CMAC](https://en.wikipedia.org/wiki/One-key_MAC)
- [UMAC](https://en.wikipedia.org/wiki/UMAC)

# Ciphers

- [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)
  - same params apply to Twofish, Serpent, and other AES finalists
- [Salsa20, Chacha20](https://en.wikipedia.org/wiki/Salsa20)
  - see also [DJB's page](https://cr.yp.to/snuffle.html)

# Cipher Modes

- [ECB, CBC, CFB, OFB, CTR](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation)
- [authenticated encryption](https://en.wikipedia.org/wiki/Authenticated_encryption)
- [OCB](https://en.wikipedia.org/wiki/OCB_mode) - AEAD, stream, nonce
  - TAGLEN affects nonce, so must be set before encrypt/decrypt
  - 3 versions, latest is [OCB3](https://tools.ietf.org/html/rfc7253)
  - requires 128-bit block cipher
- [GCM](https://en.wikipedia.org/wiki/Galois/Counter_Mode) - AEAD, stream, nonce
  - tag may be *truncated* to 128, 120, 112, 104, or 96 bits (or even 64 or 32)
  - requires 128-bit block cipher
  - recommends 96-bit IV/nonce
- [EAX](https://en.wikipedia.org/wiki/EAX_mode) - AEAD, stream, nonce
- unsupported
  - [CCM](https://en.wikipedia.org/wiki/CCM_mode) - AEAD, stream, nonce
    - [a critique](http://web.cs.ucdavis.edu/~rogaway/papers/ccm.pdf)
  - [CWC](https://en.wikipedia.org/wiki/CWC_mode)
  - [IAPM](https://en.wikipedia.org/wiki/IAPM_(mode))

# Public-key crypto

EdDSA, curve 25519, etc
- https://en.wikipedia.org/wiki/EdDSA
- [EdDSA rfc8032](https://tools.ietf.org/html/rfc8032)
- [EdDSA / Ed25519](https://tools.ietf.org/html/draft-josefsson-eddsa-ed25519-03)
- [Elliptic curves for security rfc7748](https://tools.ietf.org/html/rfc7748)
- https://github.com/openssl/openssl/issues/2048
- https://github.com/openssl/openssl/issues/487 support for EdDSA (Ed25519 & Ed448)

# Password Hashing

- [PHC spec](https://github.com/P-H-C/phc-string-format/blob/master/phc-sf-spec.md)
- [Passlib](https://passlib.readthedocs.io/en/stable/)

----
# Misc, implementation

- using ECDH in gcrypt (not documented!)
  - https://github.com/keybase/keybase-issues/issues/1738
  - https://git.libssh.org/projects/libssh.git/tree/src/ecdh_gcrypt.c
  - https://github.com/PayalAnand/gnupg-ecc/issues/1
