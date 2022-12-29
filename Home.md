Welcome to the Cm7b5 wiki!

## Compiler architecture
### [Compiling toolchain](wiki/Compiling-toolchain)
### [Compiler components](wiki/Compiler-components)

## Tutorial examples
### [Tokenizer](wiki/Tokenizer)
	git checkout tokenizer
### [RPN calculator](wiki/RPN-calculator)
	git checkout rpn
### [Expression calculator (LL1)](wiki/Recursive-descent-expression-calculator)
	git checkout recursive
### [Expression calculator (LR)](wiki/Yacc-based-expression-calculator)
	git checkout interpreter
### [x86 code generation (one pass)](wiki/One-pass-x86-compiler)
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

* [function arguments](wiki/Function-arguments)
* [iterative Fibonacci series](wiki/iterative-Fibonacci-series)
* [recursive Fibonacci series](wiki/recursive-Fibonacci-series)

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
