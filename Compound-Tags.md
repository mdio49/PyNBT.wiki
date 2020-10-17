Compound tags are a special type of tag that contains an unordered collection of other tags. These tags can be of any type, including other compound tags themselves, which would form a tree-like structure. Compound tags can be initialised using the `TAG_Compound` class like any normal tag, however, unlike other tags, compound tags do not take a value as one of their arguments in the constructor.
```
import nbt
from nbt.tags import *

compound = TAG_Compound("MyComp")
```

## Adding Tags
Tags can be added to the compound using the `add` function.
```
compound.add(TAG_Int("X", 35))
compound.add(TAG_String("Text", "Hello"))
```

By default, this method will fail if a tag with the given name already exists inside the compound, unless we set `replace=True`.
```
compound.add(TAG_String("Text", "My New Text"), replace=True)
```

Compound tags are converted into Python dictionaries when they are expressed as strings, thus we can view the current structure of the compound after executing the above lines of code by printing it directly to the console:
 ```
print(compound)
```
The output of the above code would be `{'X': 35, 'Text': 'My New Text'}`.

## Retrieving Tags
Tags within the compound can be indexed by their name (similar to Python dictionaries), which allows the value of the tag to be extracted and modified:
```
print(compound['Text'])
compound['X'] = 20
```
Note that if the indexed tag is of type `TAG_Compound` or `TAG_List`, then tag indexing will return the entire `NBTTag` instance instead of the value of the tag (since these tag types don't necessarily have a value, strictly speaking). In these cases, the second line would be invalid, as you can't explicitly set a value for these tags.

For other tag types, if you really need to retrieve the actual `NBTTag` instance of the tag instead of just its value, then this is possible using the `get` function:
```
tag = compound.get("Text")
tag.value = "My Even Newer Text"
print(compound)  # Output: {'X': 35, 'Text': 'My Even Newer Text'}
```
Notice how the `NBTTag` instance is still bound to the compound tag.

## Removing Tags
Tags can be removed from the compound using the `del` operator. For example; the following will remove the tag with the name "X" from the compound:
```
del compound['X']
```

## Creating Compounds from Python Dictionaries
It is also possible to create compounds from Python dictionaries. This is purely implemented for syntactical convenience and shouldn't be relied upon as an actual data format. Consider the following example:
```
tag = TAG_Compound.from_dict("NewComp", {
    'X': 1,
    'Y': 5,
    'Z': 7,
    'Motion': [
        0.5,
        0.7,
        1.2
    ],
    'Rotation': [
        (90, 'f'),
        (0, 'f')
    ],
    'Health': (20, 'f'),
    'Armor': (10, 's'),
    'Array': ('B', [10, 10, -120]),
    'Scores': ('I', [100, -400, 15245]),
    'Flags': [
        {
            'id': "can_fly",
            'value': True
        },
        {
            'id': "can_swim",
            'value': False
        }
    ]
})
```
Here, each key-value pair defined a new tag in the compound; the key corresponds to the name of the tag, and the value corresponds to its value, where the type of the tag is automatically determined based on the value's type. This defaults to `TAG_Int` for integer values and `TAG_Double` for decimal values, however, the tag's type may be explicitly defined using a tuple pair, where the first element indicates the value, and the second element is a character literal indicating the tag's type (i.e. 'b', 's', 'i', 'l', 'f' or 'd' corresponding to `TAG_Byte`, `TAG_Short`, `TAG_Int`, `TAG_Long`, `TAG_Float` and `TAG_Double` respectively).

Lists can be defined using square brackets `[ ]` as you normally would in Python where each element in the list contains the values to be added to the NBT list (can use tuple pairs here as well to explicitly state the type). Other compound tags may also be defined using curly brackets `{ }`, in which case the same parsing process is applied recursively to that compound.

For arrays (i.e. `TAG_ByteArray`, `TAG_IntArray` and `TAG_LongArray`), the data type needs to be explicitly stated using a tuple pair. In this case, the first element of the tuple contains a character literal indicating the array's type (can be either 'B', 'I' or 'L' for the aforementioned array types respectively), and the second element is a Python list containing the elements of the array.