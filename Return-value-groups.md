# Return value groups

Sometimes you may need to work with data that some function returned. But how can you do that?

Let's say you want to set the BARREL `X` to the sum of numbers 1 and 15. You write this code:
```
SAIL ON WIKI

REQUEST BARREL X
SET X TO (ADD 1 TO 15)
```

The parentheses indicate, that the value the `ADD` function return should be set to `X`.

This works not only with `SET` but with every function in Boat.