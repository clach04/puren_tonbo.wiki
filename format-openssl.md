Don't use, the OpenSSL library is great the command line tool is deliberately no longer maintained/developed an does not offer access to any authenticated encryption (such as AES256-GCM or ChaCha20-Poly1305).
No control over KDF interactions and limited KDF mechanisms.
Can use encrypt-then-mac using BLAKE2 or SHA-3.

## Resources

  * 
