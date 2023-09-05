LIST can hold any amount of other variables, the types of these variables doesn't matter. Its default value is an empty list.

# Implementations
## ADD ANY TO LIST

Addes the first argument to the list.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L
ADD "TEST" TO L
ADD YES TO L
```

# Methods

## CONTAINS

Checks whether is the element specified contained in the list.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L
ADD 2 TO L

BROADCAST (L.CONTAINS 2)
```

## GET

Allows you to access the elements in the list. Indexes of the list always start from 0.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L
ADD 2 TO L

BROADCAST (L.GET 0)
```

Throws `NotInRange` error if the index is out of bounds.

## JOIN

Joins the list elements together with a PACKAGE.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L
ADD 2 TO L

BROADCAST (L.JOIN ", ")
```

## LENGTH

Returns the length of the list.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L

BROADCAST (L.LENGTH)
```

## REMOVE

Removes the element at specified index. Indexes of the list always start from 0.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L
ADD 1 TO L

L.REMOVE 0
```

Throws `NotInRange` error if the index is out of bounds.

## REPLACE

Replaces the element at the index specified with the second argument. Indexes of the list always start from 0.

```
SAIL ON WIKI

REQUEST LIST L

ADD 5 TO L
ADD 2 TO L

BROADCAST (L.REPLACE 0 9)
```

Throws `NotInRange` error if the index is out of bounds.

