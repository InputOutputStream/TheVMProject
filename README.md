# THOTH VM

A small **16-bit virtual machine written in C**, built to learn how a CPU fetches, decodes and executes instructions.

> **Status: early prototype.** Three instructions work; there is no assembler or program loader yet.

## What it does today

- 16-bit machine with 64 KB of memory and six registers: `AX`, `BX`, `CX`, `DX`, `SP`, `IP`.
- Instruction set: `mov` (load an immediate into `AX`), `nop`, `hlt`.
- Each opcode has a declared size; the executor looks it up, decodes the operands and dispatches.
- Error handling for out-of-range execution (VM "segfault") and for a clean halt (`hlt` prints the value of `AX`).
- `main()` hand-assembles and runs a demo program: `mov ax, 5; nop; hlt`.

## Build and run

Requires a C compiler, `make`, and the **`libbu`** helper library (`birchutils.h`, linked with `-lbu`).

```bash
cd THOTH_VM
make
./THOTH_VM
```

The executor prints each decoded instruction, then `ax = 00000005` and `System halted`.

## Layout

| File | Role |
|---|---|
| `THOTH_VM/THOTH_VM.h` | types, registers, opcode table, error codes |
| `THOTH_VM/THOTH_VM.c` | opcode map, decoder, executor, demo program |
| `THOTH_VM/Makefile` | build (`-std=c2x`, `-lbu`) |

## Roadmap

- More opcodes: arithmetic, comparisons, jumps, stack operations (`SP` is already allocated).
- A loader that reads programs from a file instead of building them in `main()`.
- The header sketches a serial port and a floppy drive as future devices.
- Possible execution target for my toy compilers (e.g. [OngolaCompiler](https://github.com/InputOutputStream/OngolaCompiler)).

## License

See [LICENSE](LICENSE).
