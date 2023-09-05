PACKAGE is text string. Its default value is `""`.

```
SAIL ON WIKI

REQUEST PACKAGE X
BROADCAST X
```

# Implementations
## ADD PACKAGE TO PACKAGE

Addes to PACKAGEs together.

```
SAIL ON WIKI

ADD "BOAT" TO "LANG"

REQUEST PACKAGE X

ADD "TEST" TO X
```

The first PACKAGE is always first in the final PACKAGE!

If the second value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

## MUTLIPLY PACKAGE BY BARREL

Repeats the PACKAGE specified number of times.

```
SAIL ON WIKI

MULTIPLY "YAY! " BY 3

REQUEST PACKAGE X

MULTIPLY X BY 2
```

If the first value is a reference to a variable (as in the third example above), the value of that variable will be overwritten.

## REPACK PACKAGE TO BARREL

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

# Methods

## LOWERCASE

Converts the PACKAGE into a lowercase version.

```
SAIL ON WIKI

REQUEST PACKAGE X

SET X TO "TEST"

BROADCAST (X.LOWERCASE)
```

## UPPERCASE

Converts the PACKAGE into an uppercase version.

```
SAIL ON WIKI

REQUEST PACKAGE X

SET X TO "test"

BROADCAST (X.UPPERCASE)
```

## SPLIT

Splits the PACKAGE using a delimiter and forms a new list.

```
SAIL ON WIKI

REQUEST PACKAGE X

SET X TO "THIS SPLITS THE TEXT WITH SPACES"

BROADCAST (X.SPLIT " ")
```
