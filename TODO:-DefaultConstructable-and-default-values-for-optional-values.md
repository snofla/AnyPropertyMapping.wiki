**AnyPropertyMapping** right now makes the assumption that any operations that encounter **nil** values for either the _RHS_ or _LHS_ keypath value will use the _default value_.
To assist in these implied conversions, it uses a ***DefaultConstructable*** protocol for well-known Swift types.
In the 1.0.x notes I write that if you don't need that behaviour, exclude the optional property from a mapping.

This is a slightly philosophical issue: does **nil** represent a default value (as **AnyPropertyMapping** does right now), or does it represent a value that should be ignored by mapping operations? 

This is probably something that could be resolved by using an additional argument to the **PropertyMapping** constructor, that tells mapping operations to do either.
