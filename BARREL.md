BARREL is simply a fraction. I's default value is `0`.

```
SAIL ON WIKI

REQUEST BARREL X
BROADCAST X
```

The fractions are written using the following syntax: `x/y`.

# Implementations
## ADD BARREL TO BARREL

Addes to BARRELs together.

```
SAIL ON WIKI

ADD 1 TO 1
ADD 2/38 TO 12/90

REQUEST BARREL X

ADD 5 TO X
```

If the second value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

## DIVIDE BARREL BY BARREL

Divides the first BARREL by the second BARREL.

```
SAIL ON WIKI

DIVIDE 10 BY 2
DIVIDE 5/8 BY 1/2

REQUEST BARREL X

DIVIDE X BY 2
```

If the first value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

## MUTLIPLY BARREL BY BARREL

Multiplies the first BARREL by the second BARREL.

```
SAIL ON WIKI

MULTIPLY 10 BY 2
MULTIPLY 5/8 BY 1/2

REQUEST BARREL X

MULTIPLY X BY 2
```

If the first value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

## SUBTRACT BARREL FROM BARREL

Subtracts the **first** BARREL from the second BARREL.

```
SAIL ON WIKI

SUBTRACT 5 FROM 10
SUBTRACT 2/38 FROM 12/90

REQUEST BARREL X

SUBTRACT 5 FROM X
```

If the second value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

## REPACK BARREL TO PACKAGE

Repacks the BARREL into a PACKAGE.

```
SAIL ON WIKI

REPACK 5 TO PACKAGE
REPACK 8/12 TO PACKAGE

REQUEST BARREL X

REPACK X TO PACKAGE
```

If the second value is a reference to a variable (as in the third example above), the value of that variable will be overwritten and its type will be changed.

# Methods

## DECIMAL

Return a decimal representation of the BARREL. The value returned is a PACKAGE.

```
SAIL ON WIKI

REQUEST BARREL X

SET X TO 1/4

BROADCAST (X.DECIMAL)
```
