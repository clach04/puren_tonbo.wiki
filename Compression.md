## Compressed only, no encryption


  * Gzip - see https://github.com/clach04/puren_tonbo/?tab=readme-ov-file#gzip

https://github.com/clach04/puren_tonbo/issues/81

## Encryption and Compression

  * zip files (note, can have encrypted with no compression - https://github.com/clach04/puren_tonbo/wiki/format-zip)
  * pgp format uses none or zip (can support zlib and bzip2). See https://www.gnupg.org/documentation/manuals/gnupg/GPG-Esoteric-Options.html and flag `--compress-algo`


### PGP

Ectraxt from https://www.gnupg.org/documentation/manuals/gnupg/GPG-Esoteric-Options.html

> zlib" is RFC-1950 ZLIB compression. "zip" is RFC-1951 ZIP compression which is used by PGP. "bzip2" is a more modern compression scheme that can compress some things better than zip or zlib, but at the cost of more memory used during compression and decompression. "uncompressed" or "none" disables compression..... If all else fails, ZIP is used for maximum compatibility.

> ZLIB may give better compression results than ZIP, as the compression window size is not limited to 8k. BZIP2 may give even better compression results than that, but will use a significantly larger amount of memory while compressing and decompressing. This may be significant in low memory situations. Note, however, that PGP (all versions) only supports ZIP compression.
