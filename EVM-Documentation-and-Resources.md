[Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf)

Official Yellow Paper of the Ethereum project.
***
[Ethereum Development Tutorial](https://github.com/ethereum/wiki/wiki/Ethereum-Development-Tutorial)

Gives an example of a contract that acts a key/value store. In the [evm-assembler](https://github.com/siraben/evm-assembler) this contract is  written as follows.
```lisp
0 calldataload
sload
;; If the key is not in storage, jump to write it.
not (jumpi write_storage)
;; Already in storage, stop.
stop
(label write_storage)
;; Get the value, key.
32 calldataload
0 calldataload
;; Store it.
sstore
stop
```
***
[Notes on the EVM](https://github.com/CoinCulture/evm-tools/blob/master/analysis/guide.md)

A readable guide on the details of the EVM and bytecode.

***
[EVM Illustrated](https://takenobu-hs.github.io/downloads/ethereum_evm_illustrated.pdf)

