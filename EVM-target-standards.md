All the experimental work's been done with siraben's [EVM assembler](github.com/siraben/evm-assembler).
  
  
## Creation Bytecode Standards

To be discovered...
  
  
## Runtime Bytecode Stadards

Mainly using the [documentation of Solidity](https://solidity.readthedocs.io/en/v0.6.10/abi-spec.html) and that of [LLL](https://lll-docs.readthedocs.io/en/latest/lll_abi.html)

### Function selector
The first four bytes of the call data for a function call specifies the function to be called. It is the first (left, high-order in big-endian) four bytes of the Keccak-256 hash of the signature of the function. The signature is defined as the canonical expression of the basic prototype without data location specifier, i.e. the function name with the parenthesised list of parameter types. Parameter types are split by a single comma - no spaces are used.

### Argument encoding
Starting from the fifth byte, the encoded arguments follow. This encoding is also used in other places, e.g. the return values and also event arguments are encoded in the same way, without the four bytes specifying the function.


### Types
The following elementary types exist:
  
* `uint<M>`: unsigned integer type of `M` bits, `0 < M <= 256`, `M % 8 == 0`. e.g. `uint32`, `uint8`, `uint256`.
* `int<M>`: two’s complement signed integer type of `M` bits, `0 < M <= 256`, `M % 8 == 0`.
* `address`: equivalent to `uint160`, except for the assumed interpretation and language typing. For computing the function selector, address is used.
* `uint`, `int`: synonyms for `uint256`, `int256` respectively. For computing the function selector, `uint256` and `int256` have to be used.
* `bool`: equivalent to `uint8` restricted to the values `0` and `1`. For computing the function selector, `bool` is used.
* `fixed<M>x<N>`: signed fixed-point decimal number of `M` bits, `8 <= M <= 256`, `M % 8 ==0`, and `0 < N <= 80`, which denotes the value `v` as `v / (10 ** N)`.
* `ufixed<M>x<N>`: unsigned variant of `fixed<M>x<N>`.
* `fixed`, `ufixed`: synonyms for `fixed128x18`, `ufixed128x18` respectively. For computing the function selector, `fixed128x18` and `ufixed128x18` have to be used.
* `bytes<M>`: binary type of `M` bytes, `0 < M <= 32`.
* `function`: an address (20 bytes) followed by a function selector (4 bytes). Encoded identical to `bytes24`.

The following (fixed-size) array type exists:
* `<type>[M]`: a fixed-length array of `M` elements, `M >= 0`, of the given type.

The following non-fixed-size types exist:
* `bytes`: dynamic sized byte sequence.
* `string`: dynamic sized unicode string assumed to be UTF-8 encoded.
* `<type>[]`: a variable-length array of elements of the given type.

Types can be combined to a tuple by enclosing them inside parentheses, separated by commas:
* `(T1,T2,...,Tn)`: tuple consisting of the types `T1`, …, `Tn`, `n >= 0`


### Formal Specification of the Encoding
Static types are encoded in-place and dynamic types are encoded at a separately allocated location after the current block.

The following types are called “dynamic”:
* `bytes`
* `string`
* `T[]` for any `T`
* `T[k]` for any dynamic `T` and any `k >= 0`
* `(T1,...,Tk)` if `Ti` is dynamic for some `1 <= i <= k`

All other types are called “static”.
  
  
`enc`, the actual encoding, is a mapping of values of the ABI types to binary strings such that `len(enc(X))` depends on the value of `X` if and only if the type of `X` is dynamic.
  
For any ABI value `X`, we recursively define `enc(X)`, depending on the type of `X` being:
* `uint<M>`: `enc(X)` is the big-endian encoding of `X`, padded on the higher-order (left) side with zero-bytes such that the length is 32 bytes.

* `address`: as in the `uint160` case

* `int<M>`: `enc(X)` is the big-endian two’s complement encoding of `X`, padded on the higher-order (left) side with `0xff` bytes for negative `X` and with zero-bytes for non-negative `X` such that the length is 32 bytes.

* `bool`: as in the `uint8` case, where `1` is used for true and `0` for false

* `fixed<M>x<N>`: `enc(X)` is `enc(X * 10**N)` where `X * 10**N` is interpreted as a `int256`.

* `fixed`: as in the `fixed128x18` case

* `ufixed<M>x<N>`: `enc(X)` is `enc(X * 10**N)` where `X * 10**N` is interpreted as a `uint256`.

* `ufixed`: as in the `ufixed128x18` case

* `bytes<M>`: `enc(X)` is the sequence of bytes in `X` padded with trailing zero-bytes to a length of 32 bytes.

* `(T1,...,Tk)` for `k >= 0` and any types `T1, …, Tk`

`enc(X) = head(X(1)) ... head(X(k)) tail(X(1)) ... tail(X(k))`

where `X = (X(1), ..., X(k))` and head and tail are defined for `Ti` as follows:

if `Ti` is static:

`head(X(i)) = enc(X(i)) and tail(X(i)) = "" (the empty string)`

otherwise, i.e. if `Ti` is dynamic:

`head(X(i)) = enc(len( head(X(1)) ... head(X(k)) tail(X(1)) ... tail(X(i-1)) )) tail(X(i)) = enc(X(i))`

Note that in the dynamic case, `head(X(i))` is well-defined since the lengths of the head parts only depend on the types and not the values. The value of `head(X(i))` is the offset of the beginning of `tail(X(i))` relative to the start of `enc(X)`.

* `T[k]` for any `T` and `k`:

`enc(X) = enc((X[0], ..., X[k-1]))`

i.e. it is encoded as if it were a tuple with `k` elements of the same type.

* `T[]` where `X` has `k` elements (`k` is assumed to be of type `uint256`):

`enc(X) = enc(k) enc([X[0], ..., X[k-1]])`

i.e. it is encoded as if it were an array of static size `k`, prefixed with the number of elements.

* `bytes`, of length `k` (which is assumed to be of type `uint256`):

`enc(X) = enc(k) pad_right(X)`, i.e. the number of bytes is encoded as a `uint256` followed by the actual value of `X` as a byte sequence, followed by the minimum number of zero-bytes such that `len(enc(X))` is a multiple of 32.

* `string`

`enc(X) = enc(enc_utf8(X))`, i.e. `X` is utf-8 encoded and this value is interpreted as of bytes type and encoded further. Note that the length used in this subsequent encoding is the number of bytes of the utf-8 encoded string, not its number of characters.
  
  
A call to the function `f` with parameters `a_1, ..., a_n` is encoded as

`function_selector(f) enc((a_1, ..., a_n))`
and the return values `v_1, ..., v_k` of `f` are encoded as
`enc((v_1, ..., v_k))`
i.e. the values are combined into a tuple and encoded.