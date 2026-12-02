# portfilo
https://twinkle410.github.io/twinkle-portfolio/index.html

uan 102396334130


No. QUESTIONS
1. Write a short note on: Distributed object-based system and Distributed File 
System in details.
2. Explain Distributed Web based System in details.
3. Explain hash function: MD5 and public key crypto systems: RSA. 
4. What is Denial of Service? Explain briefly.
5. Briefly explain distributed commit and recovery in distributed systems.
6. Explain the common approaches to user authentication. Discuss digital signature in 
detail.
7. Explain Backward and Forward recovery strategies. Discuss Byzantine agreement 
problem of process resilience.
8. Explain the technique to avoid the faults in distributed systems
9. Why mutual exclusion is more complex in distributed systems? Categorize
and compare mutual exclusion algorithms.
10. How Authentication is different from Authorization? What are
the common approaches of user Authentication?
11. Explain Firewall and LDAP in detail. 
12. What is cryptography? What is the use of cryptography? Describe kerberos 
authentication with neat diagram.
13. Write short note on various security services. Discuss Access Control in brief.
14. Explain the DNS name service and bind implementation of DNS.
 15 What is DFS? Also write the features of DFS.


https://share.gemini.google/rDbenXc9TpYJ
1.	Compiler – Definition and Working (4 Marks)
Definition:
A compiler is system software that translates a program written in a high-level language (source code) into an equivalent low-level language (target code). It also detects and reports errors during compilation.
Working of Compiler:
A compiler works in the following six phases:
1.	Lexical Analysis: Converts source code into tokens.
2.	Syntax Analysis: Checks the grammatical structure of the program.
3.	Semantic Analysis: Checks the meaning and data type compatibility.
4.	Intermediate Code Generation: Generates an intermediate representation of the source code.
5.	Code Optimization: Improves code efficiency by reducing execution time and resource usage.
6.	Code Generation: Converts intermediate code into target machine or assembly code.
Example: GCC compiler translates C programs into machine code.

2.	Compiler vs Interpreter
3.	Compiler: A compiler is system software that translates a source program into equivalent target code before execution.
4.	Interpreter: An interpreter is system software that translates and executes a source program instruction by instruction at runtime.
Sr. No.	Compiler	Interpreter
1	Translates the entire program before execution.	Translates and executes instructions at runtime.
2	Execution is generally faster.	Execution is generally slower.
3	Initial translation takes more time.	Execution can begin without full compilation.
4	Generally generates separate target code.	Generally does not generate a separate executable file.
5	Reports errors during compilation.	Reports errors during interpretation and execution.
6	Compiled code can be executed repeatedly without recompilation.	Interpretation is required during execution.
7	Examples: C, C++, Go.	Examples: Python, Ruby.


3. Assembler, Linker, Loader and Preprocessor (GTU – 4 Marks)
1. Assembler
An assembler is system software that converts assembly language code into equivalent machine code (object code).
Example: ADD R1, R2, R3 → Binary machine instruction.
2. Linker
A linker is system software that combines multiple object files and required library files into a single executable program. It also resolves external function and variable references.
Example: Linking a C program's object file with the library containing printf().
3. Loader
A loader is system software that loads an executable program from secondary memory into main memory (RAM), prepares it for execution and transfers control to the program.
4. Preprocessor
A preprocessor is system software that processes the source program before compilation.
It performs macro expansion, header file inclusion and conditional compilation.
Example: #include, #define, #ifdef.
 




4. One-Pass and Two-Pass Compiler (GTU – 4 Marks)
Pass: A pass is one complete traversal of the source program or its intermediate representation by the compiler.
1. One-Pass Compiler
A one-pass compiler processes the source program only once and generates the target code in a single pass.
•	Compilation is faster.
•	Requires less memory in general.
•	Provides limited code optimization.
•	Suitable for relatively simple programming languages.
2. Two-Pass Compiler
A two-pass compiler processes the program in two separate passes to generate target code.
•	First Pass: Analyzes the source code, creates a symbol table and generates intermediate code.
•	Second Pass: Processes intermediate code, performs optimization and generates target code.
 
Difference between One-Pass and Two-Pass Compiler
One-Pass Compiler	Two-Pass Compiler
Processes the program once.	Processes the program twice.
Faster compilation.	Relatively slower compilation.
Generally requires less memory.	Generally requires more memory.
Limited code optimization.	Better scope for code optimization.
Forward references are difficult to handle.	Forward references are easier to handle.
Suitable for simpler languages.	Suitable for more complex languages.

Chapter 2
5.	Role of Lexical Analyzer (GTU – 4 Marks)
Definition: A lexical analyzer, also known as a scanner, is the first phase of a compiler. It reads the source program character by character, groups characters into meaningful sequences called lexemes and generates corresponding tokens.
Functions of Lexical Analyzer
1.	Reads the source program character by character.
2.	Groups characters into lexemes and generates tokens.
3.	Removes unnecessary whitespace, tabs, newlines and comments.
4.	Detects and reports lexical errors, such as invalid characters.
5.	Creates or updates symbol table entries for identifiers.
6.	Supplies tokens to the syntax analyzer (parser).
Example
Source code: int a = 10;
Lexeme	Token
int	Keyword
a	Identifier
=	Assignment operator
10	Integer constant
;	Separator
Token, Lexeme and Pattern
Term	Meaning	Example
Token	Category of a lexeme	Identifier
Lexeme	Actual character sequence	sum
Pattern	Rule used to recognize lexemes	Letter followed by letters or digits
Easy trick to remember: Lexical analyzer converts characters into tokens, while syntax analyzer checks the grammatical structure of those tokens.




Token, Lexeme and Pattern (GTU – 4 Marks)
1. Token
A token is a category or class of lexemes recognized by the lexical analyzer.
Example: Keyword, Identifier, Operator, Constant.
A token is generally represented as:
<Token Name, Attribute Value>
2. Lexeme
A lexeme is an actual sequence of characters in the source program that matches the pattern of a token.
Example: int, sum, 10, +.
3. Pattern
A pattern is a rule that describes the structure of lexemes belonging to a particular token. It is generally represented using a regular expression.
Example: An identifier starts with a letter or underscore, followed by letters, digits or underscores.
Example
Consider the source program:
int sum = 10 + 20;
Token	Lexeme	Pattern
Keyword	int	Reserved word
Identifier	sum	[a-zA-Z_][a-zA-Z0-9_]*
Assignment operator	=	=
Integer constant	10	[0-9]+
Arithmetic operator	+	\+
Integer constant	20	[0-9]+
Separator	;	;
Relationship between Token, Lexeme and Pattern
Easy trick to remember:
•	Token: Category (What type is it?)
•	Lexeme: Actual value (What is written?)
•	Pattern: Rule (How is it identified?)




