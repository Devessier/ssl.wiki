The `ssl` 42 project is made of 3 subprojects. The objective is to rewrite some cryptographic algorithms.

In the first subproject we will recreate MD5 and SHA-256.

## MD5

The implementation of the MD5 algorithm is defined [there](https://www.ietf.org/rfc/rfc1321.txt).

The article on Wikipedia is also quite interesting: https://fr.wikipedia.org/wiki/MD5.

## SHA-256

The article on Wikipedia about SHA-2 algorithm family contains information about SHA-256: https://fr.wikipedia.org/wiki/SHA-2#SHA-256

## File reading

We will have to read files intelligently, that is having a reader buffer of a fixed size and a destination buffer in which we read and compute operations.

One of the best way would be to be inspired by [this method](https://github.com/Devessier/joy/blob/master/reader.c).