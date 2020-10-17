NBT files are compressed binary files that contain NBT tags with a structure that follows the standard Minecraft [NBT format](https://minecraft.gamepedia.com/NBT_format). These can be manipulated using the `NBTFile` class.

```
import nbt
from nbt.tags import *

file = nbt.NBTFile("data.nbt", mode='create')
```

There are 3 possible file modes:
* **create** - Creates a new file and opens it for reading, overwriting the contents of the original file if it already exists.
* **load** - Loads the file at the given path, raising a `FileNotFound` error if the file doesn't exist.
* **modify** - Combines the functionality of **create** and **load**, creating a new file if it doesn't exist, or loading the NBT data from the file if it does exist.

Each `NBTFile` contains a root compound tag, which can be accessed via the `root` property. This tag can then be used to add, modify and remove tags from the NBT file.
```
file.root.add(TAG_Int("A", 100))
file.root.add(TAG_String("Text", "Hello"))

comp = TAG_Compound("Position")
comp.add(TAG_Double("X": 10.5))
comp.add(TAG_Double("Y": -8.25))
comp.add(TAG_Double("Z": 6.4))
file.root.add(comp)

file.save()
```
Note that the `save()` method must be used in order to save the NBT file to the disk after making changes to it.

Another thing to point out is that most NBT files in Minecraft contain a single nameless compound tag inside the root tag of the NBT file, which contains all the other tags in the file. This means that the tags would need to be accessed via `root[""]` instead of just `root`, for example:
```
file2 = nbt.NBTFile("level.dat", mode='load')
print(file2.root[""]["Data"]["LevelName"])
```

It is also possible to use Python's `with`-`as` structure with NBT files:
```
with nbt.NBTFile("nbt.dat", mode='create') as file:
    file.root.add(TAG_Int("Test", 3))
```
The file remains open as long as the `NBTFile` instance is alive (i.e. it will be closed when the deconstructor for the `NBTFile` instance is called). You could use the `del` operator to explicitly close the file (and destroy the accompanying `NBTFile` instance) when you're done with it, however, with this structure, the lifetime of the `NBTFile` instance remains contained within the `with` block, which is typically better style as it reduces the chance of having lingering open file pointers that are no longer being used.