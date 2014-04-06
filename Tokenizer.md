## String tokenizer
  * Match regular expressions in a text.
  * Return text content associated with the regexp

## Lex-based number tokenizer
	git checkout tokenizer
	git clean -f
	make
	echo "123 * + 456 -" | ./tokenizer
	echo "123 hello" | ./tokenizer
