# Libraries
- [OpenSSL/libcrypto](https://www.openssl.org/docs/manmaster/man3/)
- [Nettle](https://www.lysator.liu.se/~nisse/nettle/nettle.html)
- [GCrypt](https://www.gnupg.org/documentation/manuals/gcrypt/)

# Digests

# MACs

[Message authentication codes](https://en.wikipedia.org/wiki/Message_authentication_code)
- [HMAC](https://en.wikipedia.org/wiki/Hash-based_message_authentication_code) - 
  [RFC 2104](https://tools.ietf.org/html/rfc2104)
- [Poly1305](https://en.wikipedia.org/wiki/Poly1305) -
  [RFC 7539](https://tools.ietf.org/html/rfc7539)
- [OMAC/CMAC](https://en.wikipedia.org/wiki/One-key_MAC)
- [UMAC](https://en.wikipedia.org/wiki/UMAC)

# Ciphers

# Cipher Modes

- [ECB, CBC, CFB, OFB, CTR](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation)
- [authenticated encryption](https://en.wikipedia.org/wiki/Authenticated_encryption)
- [OCB](https://en.wikipedia.org/wiki/OCB_mode) - AEAD, stream, nonce
  - TAGLEN affects nonce, so must be set before encrypt/decrypt
  - 3 versions, latest is [OCB3](https://tools.ietf.org/html/rfc7253)
  - requires 128-bit block cipher
- [CCM](https://en.wikipedia.org/wiki/CCM_mode) - AEAD, stream, nonce
  - [a critique](http://web.cs.ucdavis.edu/~rogaway/papers/ccm.pdf)
- [GCM](https://en.wikipedia.org/wiki/Galois/Counter_Mode) - AEAD, stream, nonce
  - tag may be *truncated* to 128, 120, 112, 104, or 96 bits (or even 64 or 32)
  - requires 128-bit block cipher
  - recommends 96-bit IV/nonce
- [EAX](https://en.wikipedia.org/wiki/EAX_mode) - AEAD, stream

- unsupported
  - [CWC](https://en.wikipedia.org/wiki/CWC_mode)
  - [IAPM](https://en.wikipedia.org/wiki/IAPM_(mode))
