## Reverse Polish Notation
RPN, or postfix notation, 
  * Can be evaluated without parenthesis.
  * Well fitted for stack-based machines.

## Lex-based RPN calculator
	git checkout rpn
	git clean -f
	make
	echo "123 5 4 * - 3 - 4 /" | ./rpn
