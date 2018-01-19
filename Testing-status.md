# pkey

RSA:
- All agree on {sign, encrypt} with pkcs1-v1.5 padding.
- PSS: implemented by {libcrypto, gcrypt}
  - libcrypto sign => gcrypt verify OKAY
  - gcrypt sign => libcrypto verify FAIL
- OAEP: implemented by {libcrypto, gcrypt}, OKAY
