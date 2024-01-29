Here you can find all the errors that can be thrown when you run your Boat file. 

# Error messages

When the error is thrown, a message similar to the following is printed to the console:

```
A critical error occurred!
| Name: InvalidSyntax
| Message: Unexpected token 'adsjhk'.
|
| adsjhk
| ~~~~~~
| 
| on line 1, characters 0-5
```

The message shows you the name of the error, the message provided, optionaly the line and the region of code that caused the error.

Errors on this page can be found using the error name.

# Errors

## `DivisionByZero`

This error occurs when the program tries to divide by zero.

### How to fix?

Make sure that the value that is being divided by is not zero.

## `FileNotFound`

This error occurs when the file requested by the FILE library cannot be found.

### How to fix?

Check if the file exists or if there isn't any typo in the file name.

## `IOException`

This error occurs when there is a problem in reading or writing to a file. 

### How to fix?

Check if the file exists or if there isn't any typo in the file name.

## `InvalidBarrelFormat`

This error occurs when the PACKAGE that is being parsed to a BARREL cannot be parsed due to its invalid format.

### How to fix?

Check if the value provided is a valid number format.

## `InvalidFunctionSignature`

This error occurs when a function is called with wrong, missing or excess arguments. Always refer to the message provided, it tells you more details on why the error has occurred.

### How to fix?

Check the function definition and compare it to the invalid usage that is causing the error. Add, remove or change the characters to match the function definition.

## `InvalidSyntax`

This error occurs when the syntax of the program is invalid. Always refer to the message provided, it tells you more details on why the error has occurred.

### How to fix?

Check if the program syntax is valid.

## `MethodNotImplemented`

This error occurs when a built-in method (such as `ADD` and `REPACK`) are being called on a variable type that doesn't implement this method.

### How to fix?

Check the type documentation for the *Implementations* header to see what methods does the type implement. 

## `MismatchedTypes`

This error occurs when a function is being called but an argument has a type different to the type requested.

### How to fix?

Check the type of the argument that is being used to call the function if it matches with the argument type defined in the function definition.

## `MissingPermissions`

This error occurs when there aren't sufficient permission for the file, the file cannot be read or written to.

### How to fix?

Check if the file is not protected by some policies or if it isn't being used by another program.

## `NotInRange`

This error occurs when the index is not in the bounds of the list that is being requested from.

### How to fix?

Check if the list's length is sufficient.

## `ThreadInterrupted`

This error occurs when the program thread is sleeping (the `WAIT` function) but the thread has been interrupted.

### How to fix?

Prevent the thread interruption.

## `UnexpectedCharacter`

This error occurs in the process of tokenizing the file when an unexpected character is encountered.

### How to fix?

Remove the unexpected character.

## `UnexpectedToken`

This error occurs when an operator cannot be tokenized as it isn't well typed.

### How to fix?

Check if the operator written is valid: if not, change the characters to make a valid operator. Valid operators are `==`, `<=`, `=>`, `!=`, `!`, `<` and `>`.

## `UnknownFunction`

This error occurs when the function called has not been defined.

### How to fix?

Check if the function has been defined or whether there isn't a typo in the function name.

## `UnknownIdentifier`

This error occurs when the identifier that is being exported cannot be found.

### How to fix?

Check if the identifier has been defined or whether there isn't a typo in the identifier name.

## `UnknownMethod`

This error occurs when the method called on a variable has not been defined.

### How to fix?

Check if the method exists or if there isn't any typo in the method name.

## `UnknownType`

This error occurs when the type of the variable that is being requested has not been defined.

### How to fix?

Check if the type has been defined, whether there isn't a typo in the type name or whether the necessary library is loaded.

## `UnknownVariable`

This error occurs when the variable requested has not been defined.

### How to fix?

Check if the variable has been defined or whether there isn't a typo in the variable name.

## `UnterminatedPackage`

This error occurs when the PACKAGE is not terminated by `"`.

### How to fix?

Add `"` to the end of the PACKAGE.