This project will use siraben's [EVM assembler](github.com/siraben/evm-assembler).

The `equ` directive provides a symbolic name for a numeric value, so writing `(a equ 500)` would allow `a` to be used wherever the value 500 is expected.

The assembler uses Forth stack convention for instructions like `>`, which is reversed from that of the EVM yellowpaper.