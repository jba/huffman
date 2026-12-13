# Huffman encoding

This package implements Huffman encoding with the following features.
There are many Huffman implementations, but I haven't found one that has all of these features.

- `NewCode` accepts frequency tables with up to 2<sup>20</sup> entries
  (indices 0 through 2<sup>20</sup> − 1). The current code generator uses
  16-bit symbol IDs and codes at most 15 bits long, so it cannot encode IDs
  above 65,535 or more than 2<sup>15</sup> distinct symbols.

- Separate representation of the code (that is, the mapping from alphabet to code bits).

- Ability to marshal/unmarshal a code to/from bytes.

- Encoding tokens as well as bytes.
