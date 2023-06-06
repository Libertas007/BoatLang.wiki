Here is an overview of all the types in Boat.

# BARREL

BARREL is simply a fraction. I's default value is `0`.

```
SAIL ON WIKI

REQUEST BARREL X
BROADCAST X
```

The fractions are written using the following syntax: `x/y`.

## Implementations
### ADD BARREL TO BARREL

Addes to BARRELs together.

```
SAIL ON WIKI

ADD 1 TO 1
ADD 2/38 TO 12/90

REQUEST BARREL X

ADD 5 TO X
```

If the second value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

### DIVIDE BARREL BY BARREL

Divides the first BARREL by the second BARREL.

```
SAIL ON WIKI

DIVIDE 10 BY 2
DIVIDE 5/8 BY 1/2

REQUEST BARREL X

DIVIDE X BY 2
```

If the first value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

### MUTLIPLY BARREL BY BARREL

Multiplies the first BARREL by the second BARREL.

```
SAIL ON WIKI

MULTIPLY 10 BY 2
MULTIPLY 5/8 BY 1/2

REQUEST BARREL X

MULTIPLY X BY 2
```

If the first value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

### SUBTRACT BARREL FROM BARREL

Subtracts the **first** BARREL from the second BARREL.

```
SAIL ON WIKI

SUBTRACT 5 FROM 10
SUBTRACT 2/38 FROM 12/90

REQUEST BARREL X

SUBTRACT 5 FROM X
```

If the second value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

### REPACK BARREL TO PACKAGE

Repacks the BARREL into a PACKAGE.

```
SAIL ON WIKI

REPACK 5 TO PACKAGE
REPACK 8/12 TO PACKAGE

REQUEST BARREL X

REPACK X TO PACKAGE
```

If the second value is a reference to a variable (as in the third example above), the value of that variable will be overwritten and its type will be changed.

## Methods

### DECIMAL

Return a decimal representation of the BARREL. The value returned is a PACKAGE.

```
SAIL ON WIKI

REQUEST BARREL X

SET X TO 1/4

BROADCAST (X.DECIMAL)
```

# PACKAGE

PACKAGE is text string. Its default value is `""`.

```
SAIL ON WIKI

REQUEST PACKAGE X
BROADCAST X
```

## Implementations
### ADD PACKAGE TO PACKAGE

Addes to PACKAGEs together.

```
SAIL ON WIKI

ADD "BOAT" TO "LANG"

REQUEST PACKAGE X

ADD "TEST" TO X
```

The first PACKAGE is always first in the final PACKAGE!

If the second value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

### MUTLIPLY PACKAGE BY BARREL

Repeats the PACKAGE specified number of times.

```
SAIL ON WIKI

MULTIPLY "YAY! " BY 3

REQUEST PACKAGE X

MULTIPLY X BY 2
```

If the first value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

### REPACK PACKAGE TO BARREL

Repacks the PACKAGE into a BARREL.

```
SAIL ON WIKI

REPACK "5" TO BARREL
REPACK "11/7" TO BARREL

REQUEST PACKAGE X

REPACK X TO BARREL
```

Throws `InvalidBarrelFormat` critical error if the PACKAGE cannot be converted.

If the second value is a reference to a variable (as in the third example above), the value of that variable will be overwritten and its type will be changed.

## Methods

### LOWERCASE

Converts the PACKAGE into a lowercase version.

```
SAIL ON WIKI

REQUEST PACKAGE X

SET X TO "TEST"

BROADCAST (X.LOWERCASE)
```

### UPPERCASE

Converts the PACKAGE into an uppercase version.

```
SAIL ON WIKI

REQUEST PACKAGE X

SET X TO "test"

BROADCAST (X.UPPERCASE)
```

### SPLIT

Splits the PACKAGE using a delimiter and forms a new list.

```
SAIL ON WIKI

REQUEST PACKAGE X

SET X TO "THIS SPLITS THE TEXT WITH SPACES"

BROADCAST (X.SPLIT " ")
```

# SWITCH

SWITCH holds a single value, either `YES` or `NO`. Its default value is `NO`.


# NONE

NONE is a placeholder type, it doesn't have any value. If you want a function to return nothing, it should return NONE.

# LIST

LIST can hold any amount of other variables, the types of these variables doesn't matter. Its default value is an empty list.

## Implementations
### ADD ANY TO LIST

Addes the first argument to the list.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L
ADD "TEST" TO L
ADD YES TO L
```

## Methods

### LENGTH

Returns the length of the list.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L

BROADCAST (L.LENGTH)
```

### REMOVE

Removes the element at specified index.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L
ADD 1 TO L

L.REMOVE 0
```

Throws `NotInRange` error if the index is out of bounds.

### JOIN

Joins the list elements together with a PACKAGE.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L
ADD 2 TO L

BROADCAST (L.JOIN ", ")
```