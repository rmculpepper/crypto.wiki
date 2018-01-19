# Interfaces

- remove random-impl --- no point
- libcrypto factory by default?
- fix encrypt/decrypt for AEAD ciphers
- add `#:key` option to digest (blake, etc) --- if I can test it, anyway
- remove cipher-get-output-size
- reflection:
  - can sign with pad/digest combo?
- support keyed digest algos (BLAKE)

pk sign padding: PSS "requires" saltlength param
- `'pss` = max length OR digest size
  - max: https://github.com/pyca/cryptography/issues/3008
- add `'(pss <saltlength>)` pad mode

pk sign as PKCS1 DigestInfo?

# Nettle

- add pkey RSA PSS support
- add pkey RSA OAEP support? (need rkt impl of OAEP)

# GCrypt

- add PSS saltlen support (needs gcrypt >= 1.7.0)
  - https://lwn.net/Articles/684508/
- shake128 digest has no fixed length
- OCB mode gives "Invalid Length" error
