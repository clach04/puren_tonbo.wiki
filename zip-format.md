There are three (well known, standard) zip formats that support encryption:
* Old ZipCrypto - not secure, not recommended
* AE-1 - AES256 (or smaller key size) includes CRC of the plain text
* AE-2 - AES256 (or smaller key size) identical to AE-1 but with no CRC of the plain text (set to 0)

There are other variants, for example some extensions are common where the meta data is encrypted.

## Resources

  * https://docs.mojolicious.org/zipdetails (zipdetails tool)
      * https://github.com/pmqs/zipdetails/
  * http://www.info-zip.org/ https://infozip.sourceforge.net/ ([zipinfo](https://infozip.sourceforge.net/UnZip.html) tool)
  * https://www.winzip.com/win/es/aes_info.html
  * https://www.winzip.com/en/
  * WinRAR - implements creation of AE-1 format zip files
