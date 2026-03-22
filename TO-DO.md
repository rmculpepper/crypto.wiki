# Interfaces

- add pk validation operation
- digests
  - support XOFs
- MAC
- KEM
- pk sign padding: PSS "requires" saltlength param
  - add `'(pss <saltlength>)` pad mode
  - max size: https://github.com/pyca/cryptography/issues/3008
- deterministic ECDSA?

# Testing

- test digests w/ key
- stress tests
- test for memory leaks

# Implementation

- change make-decrypt-context to buffer data by default for AEAD
- protect unsafe method names

## Nettle

- add pkey RSA OAEP support? (need rkt impl of OAEP)

## GCrypt

- add PSS saltlen support (needs gcrypt >= 1.7.0)
  - https://lwn.net/Articles/684508/
- shake128 digest has no fixed length

# Long term / Far out / Unlikely

- encrypted pkcs8 support: [rfc5958](https://tools.ietf.org/html/rfc5958)
- key management (PKCS_?), etc?

- securing key storage memory
  - "zero memory when done with" (memset, variants of memset that don't get optimized away)
  - advice: "don't swap key memory to disk" (gcry_malloc_secure, mlock)
  - problems:
    - GC can create copies (maybe malloc 'atomic-interior (non-moving) memory?)
    - IO can create copies, eg read pkcs8 from file, decode... file buffer may linger
  - partial solutions:
    - make-crypto-bytes: malloc 'atomic-interior (non-moving), attach zeroing finalizer
  - may need to create alt path that circumvents Racket code as much as possible
  - alternative: write crypto core in C (or similar), bind to Racket
