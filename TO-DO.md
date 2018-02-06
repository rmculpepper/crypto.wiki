# Interfaces

- add factory-version
- straighten out methods eg `aead?`, `get-block-size`, etc
- libcrypto factory by default?
- add `#:key` option to digest (blake, etc) --- if I can test it, anyway
- reflection:
  - can sign with pad/digest combo?
- protect unsafe method names

pk sign padding: PSS "requires" saltlength param
- add `'(pss <saltlength>)` pad mode
- max size: https://github.com/pyca/cryptography/issues/3008

pk sign as PKCS1 DigestInfo?

# Misc impl

- factor out pk write-key etc

# Nettle

- check rsa_pss actually available
- add pkey RSA PSS support
- add pkey RSA OAEP support? (need rkt impl of OAEP)

# GCrypt

- add PSS saltlen support (needs gcrypt >= 1.7.0)
  - https://lwn.net/Articles/684508/
- shake128 digest has no fixed length
- OCB mode gives "Invalid Length" error
