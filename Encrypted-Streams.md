This page is for those who want to know more about the encrypted file streams in mikatools. Just remember that all file operations on mikatools accept a password and a salt, so for a majority of people, the information on this page might be a bit too detailed.

See how to 
* [Encrypt text files when saving or loading](https://github.com/mikahama/mikatools/wiki/Text-file-streams)
* [Encrypt JSON and pickle](https://github.com/mikahama/mikatools/wiki/JSON-and-Pickle)

# mikatools.crypto

The mikatools.crypto file provides two classes that provide the cryptographic stream functionalities. *CryptoReadStream* and *CryptoWriteStream*.

## About the encryption used

Mikatools uses [Fernet encryption](https://cryptography.io/en/latest/fernet/). All mikatools file handlers take in a password and a salt. The key used in the cryptographic process is derived from the two in the following way:

    import base64
    from cryptography.hazmat.backends import default_backend
    from cryptography.hazmat.primitives import hashes
    from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
    kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=32,
            salt=salt.encode(),
            iterations=100000,
            backend=default_backend()
        )
    key = base64.urlsafe_b64encode(kdf.derive(password))
    f = Fernet(key)

For practical reasons, every time *write(text)* is called in *CryptoWriteStream*, the text is split by a new line (\n) and each split is encrypted separately. The line breaks are retained in the encrypted text. This is done so that *readline()* functionality in *CryptoReadStream* can easily read the file line by line. To enhance security, you can call *write(text, line_breaks=False)*, but this will make *readline()* read the entire file regardless of the line breaks in the plain text.
