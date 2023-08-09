# Set Operators

## `&` "intersection"

Coercion : number to a set with just that number

```
[1, 2, 3] & [2, 3, 4]
# [2, 3]

[2, 3, 4] & [1, 2, 3]
# [2, 3]

[1, 2, 3] & [$->mod(2)==1]
# [1, 3]

[$->mod(2)==1] & [1, 2, 3]
# [1, 3]
```

## `|` "union"

Coercion : number to a set with just that number, real set to `[$ in theSet]`

```
[1, 2, 3] & [2, 3, 4]
# [1, 2, 3, 4]

[2, 3, 4] & [1, 2, 3]
# [1, 2, 3, 4]

[1, 2, 3] & [$->mod(2)==1]
# [($ in [1, 2, 3]) or ($->mod(2)==1)]

[$->mod(2)==1] & [1, 2, 3]
# [($ in [1, 2, 3]) or ($->mod(2)==1)]
```

## `^` "exclusive or"

Coercion : number to a set with just that number, real set to `[$ in theSet]`

```
[1, 2, 3] & [2, 3, 4]
# [1, 4]

[2, 3, 4] & [1, 2, 3]
# [1, 4]

[1, 2, 3] & [$->mod(2)==1]
# [($ in [1, 2, 3]) xor ($->mod(2)==1)]

[$->mod(2)==1] & [1, 2, 3]
# [($ in [1, 2, 3]) xor ($->mod(2)==1)]
```

## `-` "subtract"

Coercion : number to a set with just that number, real set to `[$ in theSet]`

```
[1, 2, 3] & [2, 3, 4]
# [1]

[2, 3, 4] & [1, 2, 3]
# [4]

[1, 2, 3] & [$->mod(2)==1]
# [($ in [1, 2, 3]) and !($->mod(2)==1)]

[$->mod(2)==1] & [1, 2, 3]
# [($->mod(2)==1) and !($ in [1, 2, 3])]
```

# Boolean Operator

Some of these I genuinely have no idea what would happen if you were to use on description set since the way I made it work is by literally the data having a field to put its AST.

## `==` "equal"

```
1 == 1
[1, 2] == [2, 1]
```

## `<>` "unequal / !="

```
1 <> 2
[1, 2] <> []
```

## `< > <= >=` "lesser than, greater than, lesser than or equal to, greater than or equal to"

_ONLY WORKS ON TWO SINGLE NUMBERS_

```
1 < 3
3 > 1
2 <= 2
3 >= 2
```

## `in` "is superset of"

Right hand side must _NOT_ be a single number

```
1 in [1, 2]
[1] in [[1], 2]
1 in [$<5]
```

## `has` "is subset of"

Left hand side must _NOT_ be a single number

```
[1, 2] has 1
[[1], 2] has [1]
[$<5] has 1
```

## `and or xor` "and, or, exclusive or"

ONLY WORKS ON TWO BOOLEAN VALUES

```
true and true
true or false
false xor true
```

# Unary

## `-` "negative"

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER

```
-1 == -1
-[1, 2, -3] == [-1, -2, 3]
```

## `!` "negate"

ONLY WORKS ON BOOLEAN

```
!false
```

# Functions

I do plan to add function definition but I haven't implemented that, so only built-ins for now.

## `abs`

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER

```
```

## `collapse`

DOESN'T WORK ON DESCRIPTION SET

```
```

## `comb`

DOESN'T WORK ON DESCRIPTION SET

Coercion : number to a set with just that number

```
```

## `count`

DOESN'T WORK ON DESCRIPTION SET

Coercion : number to a set with just that number

```
```

## `div`

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER

```
```

## `floor`

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER

```
```

## `max`

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER, OR EMPTY SET

```
```

## `min`

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER, OR EMPTY SET

```
```

## `mod`

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER

```
```

## `offset`

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER

```
```

## `pow`

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER

```
```

## `print`

```
```

## `realize`

Coercion : number to `[$==number]`, real set to `[$ in theSet]`

```
```

## `scale`

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER

```
```

## `sum`

DOESN'T WORK ON DESCRIPTION SET, OR A SET THAT HAS ANY NON-NUMBER

```
```

## `text`

ONLY WORKS ON SINGLE NUMBER

```
```