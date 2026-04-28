# myCompiler

myCompiler is a small C compiler written in C. It can preprocess source, dump the AST, emit assembly, and build object files with a simple Makefile-based workflow.

## Features

- Preprocess C source with `-E`
- Dump the parsed AST with `-fdump-ast`
- Stop after generating assembly with `-S`
- Build object files with `-c`
- Control includes, macros, warnings, and output paths from the command line
- Run a self-hosting test flow with staged compiler builds

## Requirements

- A C toolchain with `cc`, `as`, and `make`
- A POSIX-like environment

## Build

Build the compiler with:

```sh
make
```

This produces the `8cc` executable in the repository root.

## Usage

Compile a C file to an object file:

```sh
./8cc -c hello.c
```

Write assembly instead of assembling it:

```sh
./8cc -S hello.c
```

Print preprocessed source:

```sh
./8cc -E hello.c
```

Common flags supported by the compiler include:

- `-I<path>` add an include search path
- `-D name` or `-D name=def` define a macro
- `-U name` undefine a macro
- `-o <file>` choose the output file
- `-Wall` enable warnings
- `-Werror` treat warnings as errors
- `-w` disable warnings
- `-fdump-ast` print the AST
- `-fdump-stack` print a stack trace on failure
- `-fno-dump-source` suppress source comments in emitted assembly

## Testing

Run the default test suite with:

```sh
make test
```

Other useful targets:

- `make testtest` run the test suite with the system compiler
- `make fulltest` run the staged self-hosting checks
- `make stage1`, `make stage2`, `make stage3` build successive self-hosted compiler stages

## Project Layout

- `main.c` command-line entry point and driver
- `cpp.c`, `lex.c`, `parse.c`, `gen.c` compiler pipeline
- `buffer.c`, `vector.c`, `map.c`, `dict.c`, `set.c` core utilities
- `test/` compiler and regression tests
- `include/` bundled headers used by the compiler

## License

Released under the MIT license.