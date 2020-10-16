Compound tags are a special type of tag that contains an unordered collection of other tags. These tags can be of any type, including other compound tags themselves, which would form a tree-like structure. Compound tags can be initialised using the `TAG_Compound` class like any normal tag, however, unlike other tags, compound tags do not take a value as one of their arguments in the constructor.
```
import nbt
from nbt.tags import *

compound = TAG_Compound("MyComp")
```

# Adding Tags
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

# Retrieving Tags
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

# Removing Tags
Tags can be removed from the compound using the `del` operator. For example; the following will remove the tag with the name "X" from the compound:
```
del compound['X']
```