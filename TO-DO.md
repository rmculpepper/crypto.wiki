# Interfaces

- add factory-version, factory-print-info
- fix KDF interface
- add `#:key` option to digest (blake, etc) --- if I can test it, anyway
- protect unsafe method names

pk sign padding: PSS "requires" saltlength param
- add `'(pss <saltlength>)` pad mode
- max size: https://github.com/pyca/cryptography/issues/3008

pk sign as PKCS1 DigestInfo?

# Misc impl

- use gmp pkg for nettle?
- better behavior when library not available

# Nettle

- check rsa_pss actually available
- add pkey RSA OAEP support? (need rkt impl of OAEP)

# GCrypt

- add PSS saltlen support (needs gcrypt >= 1.7.0)
  - https://lwn.net/Articles/684508/
- shake128 digest has no fixed length
