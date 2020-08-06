* Always **UTF-8**! If you save anything with mikatools, you will know the file will be read correctly in any operating system!
* In-built encryption/decryption, just pass *password* and *salt* parameters to use it!

# Saving a file

Save a file in UTF-8 format!

## open_write(file_path, allow_overwrite=True, append=False, password=None, salt="")

    form mikatools import *
    f = open_write("output.txt")
    f.write("hello")
    f.close()

The above example is a minimal one for saving data in UTF-8 format. If *allow_overwrite* is False, the stream will not write on top of an existing file. With *append* set to True, the stream will write to the end of an existing file.

If the *password* parameter is set, open_write will return a mikatools.crypto.CryptoWriteStream object. This will encrypt anything written to the stream with [Fernet](https://cryptography.io/en/latest/fernet/). This stream works almost like a regular file stream.

    form mikatools import *
    f = open_write("output.txt", password="passw0rd", salt="so_secret")
    f.write("my greatest secrets")
    f.close()


## text_dump(file_path, text, allow_overwrite=True, append=False, password=None, salt="")

This will save text to a file in UTF-8 and close the file stream. See _open_write_ for the parameters.

    from mikatools import *
    text_dump("file.txt", "text to save")

# Opening a file

Open a UTF-8 file

## open_read(file_path, password=None, salt="")

    from mikatools import *
    f = open_read("file.txt")
    for line in f:
        print(line)
    f.close()

The example above shows how to open and read a UTF-8 file.

For opening files encrypted with mikatools, just pass the *password*. This will return a mikatools.crypto.CryptoReadStream object that behaves mostly like a regular file stream.

    from mikatools import *
    f = open_read("file.txt", password="passw0rd", salt="so_secret")
    for line in f:
        print(line)
    f.close()