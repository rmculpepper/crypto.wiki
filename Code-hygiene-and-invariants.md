This is a list of things to watch out for.

# Avoid secrets in error messages

Error messages should not include potentially sensitive data. Note that even error messages with no overtly sensitive data might be useful to an attacker (cf SSL attacks), but let's make them work for it.

Don't include:
- keys
- messages (plaintext or ciphertext)
- IVs, nonces, etc
- authentication tags

Things that seem okay to include:
- sizes, including key sizes and message sizes
- algorithm names (eg `RSA` or `secp256r1`, cf `(about)` method); padding, fmt, etc
- paramgen and keygen arguments

Another worry: Other libraries (eg `asn1` and `binaryio`, in particular) try to raise helpful messages and don't know that data is sensitive.

# Avoid shared refs to mutable data

Usually, if a mutable datum (eg a bytestring) is passed to an operation, no references should be retained to it once the function returns. That includes 

- `datum->pk-key` and impls should copy key (especially for `rkt-{private,public,params}` format)
- ctx results: digest, hmac, cipher, ...? (especially rkt impls)

# Don't trust size of bytestrings

- `read-key`
- `compute-secret`
