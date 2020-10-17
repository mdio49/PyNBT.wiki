List tags are a special type of tag that contains an ordered collection of nameless tags of the same type. They can be initialised using the `TAG_List` class and take the name and type of the list as its constructor arguments.

```
import nbt
from nbt.tags import *

int_list = TAG_List("Integers", TAG_Int)
comp_list = TAG_List("Compounds", TAG_Compound)
```

If `None` is used in place of the tag type, then the list's type will be undefined until a tag is first added to it, in which case it will assume the type of that tag. This is done for compatibility purposes as some Minecraft data files do not define the type of the list if it is empty; it is strongly recommended that you explicitly define it yourself.

## Adding Items to Lists
List tags are designed to be reminiscent of Python lists and follow a similar structure. In that sense, the functions `append` and `insert` are available and can be used to add items to the list in a similar manner to regular Python lists.
```
int_list.append(5)
int_list.append(10)
int_list.insert(1, 7)
```

Alternatively, you could insert an entire tag instead of just its value, however, this doesn't many any difference as the name of the tag is ignored, and the function will dynamically construct a tag of the correct type for you if you just supply its value like above.
```
int_list.append(TAG_Int(None, 12))
int_list.prepend(TAG_Int(None, 2))
```

This, however, is not the case for lists of type `TAG_List` or `TAG_Compound`, in which case you would have to supply the entire `NBTTag` instance regardless.
```
comp = TAG_Compound(None)
comp.add(TAG_Int("A", 1))
comp.add(TAG_Int("B", 2))
comp.add(TAG_Int("C", 6))
comp_list.append(comp)

comp = TAG_Compound(None)
comp.add(TAG_Int("A", 8))
comp.add(TAG_Int("B", 5))
comp.add(TAG_Int("C", 6))
comp_list.append(comp)

comp = TAG_Compound(None)
comp.add(TAG_Int("A", 1))
comp.add(TAG_Int("B", 5))
comp.add(TAG_Int("C", 9))
comp_list.append(comp)
```

List tags are converted into Python lists when they are expressed as strings, thus we can view the current structure of the list after executing the above lines of code by printing it directly to the console:
```
print(int_list)   # Output: [2, 5, 7, 10, 12]
print(comp_list)  # Output: [{'A': 1, 'B': 2, 'C': 6}, {'A': 8, 'B': 5, 'C': 6}, {'A': 1, 'B': 5, 'C': 9}]
```

## Indexing Tags
Tags can be indexed from the list in a similar manner to Python lists:
```
print(int_list[3])    # Output: 10
print(int_list[0:2])  # Output: [2, 5]

int_list[4] = 13
print(int_list)       # Output: [2, 5, 7, 10, 13]
```


In the special case for lists of compound tags, dictionary slicing can be used in order to extract compounds that contain the tags within the dictionary given as a key. This is similar to Minecraft's [NBT path format](https://minecraft.gamepedia.com/NBT_path_format) for compound elements of a named list tag.
```
print(comp_list)                    # Output: [{'A': 1, 'B': 2, 'C': 6}, {'A': 8, 'B': 5, 'C': 6}, {'A': 1, 'B': 5, 'C': 9}]
print(comp_list[{'A': 1}])          # Output: [{'A': 1, 'B': 2, 'C': 6}, {'A': 1, 'B': 5, 'C': 9}]
print(comp_list[{'B': 5}])          # Output: [{'A': 8, 'B': 5, 'C': 6}, {'A': 1, 'B': 5, 'C': 9}]
print(comp_list[{'A': 1, 'C': 6}])  # Output: [{'A': 1, 'B': 2, 'C': 6}]
```

## Iterating through Lists
List tags can be iterated in the exact same fashion as regular Python lists:
```
count = 0
for x in int_list:
    if x > 5:
        count += 1
print(count)  # Output: 3
```

For lists of type `TAG_List` and `TAG_Compound`, the entire `NBTTag` instance is returned at each iteration step instead:
```
for comp in comp_list:
    if comp['C'] == 6:
        print(comp)

# Output: 
# {'A': 1, 'B': 2, 'C': 6}
# {'A': 8, 'B': 5, 'C': 6}
```

Note that we could use dictionary slicing to simplify the above code:
```
for comp in comp_list[{'C': 6}]:
    print(comp)
```

## Removing Tags from Lists
Tags can be removed from lists using the `del` operator (similar to regular Python lists).
```
del int_list[1]
del int_list[0:2]
print(int_list)   # Output: [10, 13]
```

In the case of dictionary slicing, all compound tags which match the given dictionary will be removed from the list.
```
del comp_list[{'A': 1}]
print(comp_list)  # Output: [{'A': 8, 'B': 5, 'C': 6}]
```