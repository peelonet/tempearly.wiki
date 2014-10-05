## Conversion methods

|Method   |Description                      |
|---------|---------------------------------|
|\__bool__|Boolean representation of object.|
|\__str__ |String representation of object. |

## Arithmetic operators

|Method     |Operator|
|-----------|--------|
|\__add__   |+       |
|\__sub__   |-       |
|\__mul__   |*       |
|\__div__   |/       |
|\__mod__   |%       |
|\__and__   |&       |
|\__or__    |\|      |
|\__xor__   |^       |
|\__lsh__   |<<      |
|\__rsh__   |>>      |
|\__cmp__   |<=>     |
|\__eq__    |==      |
|\__lt__    |<       |
|\__gt__    |>       |
|\__lte__   |<=      |
|\__gte__   |>=      |
|\__pos__   |Unary + |
|\__neg__   |Unary - |
|\__invert__|~       |
|\__inc__   |++      |
|\__dec__   |--      |

Operator `!=` is just negated version of `==`, e.g. `!(foo == bar)`.

## Subscript operators

|Method      |Example         |
|------------|----------------|
|\__getitem__|`foo[...]`      |
|\__setitem__|`foo[...] = ...`|

Maybe these should be just `__get__` and `__set__`?