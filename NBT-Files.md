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
```