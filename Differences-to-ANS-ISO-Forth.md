Since ForthC compiles forth to be used as a userland program under a separate operating system, some changes have been made in order to allow it to compile more cleanly to x64. Here is a relatively complete list of differences:

| ForthC | ANS Forth |
|--------|-----------|
| Words are compiled to labels in the ELF binary | Words are stored in the dictionary (A data structure on the heap) |
| String words (`"`) compile strings to bytes embedded in the binaries `.data` section | Strings are stored in the pad (A buffer of memory on the heap) |
| Variables are stored at a compile-time offset from the callstack (`%rbp`) | Variables are kept in the dictionary |
| Words cannot modify the syntax of the language since it is compiled | Words can create their own syntax by reading from `TIB` |
| All numbers are guaranteed 64 bits of precision | Numbers use 32 bits of precision by default, certain operations (such as `*/`) use 64 bit intermediate values |
| Calling a word that does not exist will cause an error at link time | Calling a word that does not exist will clear the stack and return the user to the terminal |
| Strings are stored null-terminated | Strings are stored with their length |
| Variables are inherently locally scoped (Since they are stored on the callstack) | Variables can be locally or globally scoped |