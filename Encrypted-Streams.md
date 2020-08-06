This page is for those who want to know more about the encrypted file streams in mikatools. Just remember that all file operations on mikatools accept a password and a salt, so for a majority of people, the information on this page might be a bit too detailed.

See how to 
* [Encrypt text files when saving or loading](https://github.com/mikahama/mikatools/wiki/Text-file-streams)
* [Encrypt JSON and pickle](https://github.com/mikahama/mikatools/wiki/JSON-and-Pickle)

# mikatools.crypto

The mikatools.crypto file provides two classes that provide the cryptographic stream functionalities. *CryptoReadStream* and *CryptoWriteStream*.

## About the encryption used

Mikatools uses [Fernet encryption](https://cryptography.io/en/latest/fernet/).
