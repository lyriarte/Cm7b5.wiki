Welcome to the Cm7b5 wiki!

## Compiler architecture
### [Compiling toolchain](wiki/Compiling-toolchain)
### [Compiler components](wiki/Compiler-components)

## Tutorial examples
### [Tokenizer](wiki/Tokenizer)
	git checkout tokenizer
### [RPN calculator](wiki/RPN-calculator)
	git checkout rpn
### [Expression calculator (LL1)](Recursive-descent-expression-calculator)
	git checkout recursive
### [Expression calculator (LR)](Yacc-based-expression-calculator)
	git checkout interpreter
### [x86 code generation (one pass)](One-pass-x86-compiler)
	git checkout c_subset_compiler

## Sample programs

### Code blocs
	git checkout code_bloc_compiler

* [Variables](wiki/Variables)
* [Loops](wiki/Loops)
* [Tests](wiki/Tests)
* [Fibonacci series](wiki/fibonacci-series---code-bloc)

### C language subset
	git checkout c_subset_compiler

* [function arguments](wiki/func_args)
* [iterative Fibonacci series](wiki/func_fib_iterative)
* [recursive Fibonacci series](wiki/func_fib_recursive)

### Helper scripts

`cm7b5` compiler script

	target=$(basename $1 .c) 
	cat $1 | ./compiler > $target.asm 
	asm7b5 $target.asm 

`asm7b5` assembler script

	target=$(basename $1 .asm) 
	yasm -f elf $target.asm 
	ld -s -o $target.bin $target.o 

## [References](wiki/References)
