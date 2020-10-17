Region files contain chunk data for a Minecraft world under the standard Minecraft [region file format](https://minecraft.gamepedia.com/Region_file_format). They can be manipulated using the `RegionFile` class.
```
import nbt

region = nbt.RegionFile("r.0.0.mca")
```

Note that this does not initially load all the chunks into memory as that would be time-consuming since the region file contains at most 32x32 = 1024 chunks. Instead, it just loads the header so it knows where to find each chunk.

## Loading Chunks
If you want to load all the chunks at once, then this can be done via the `load_all()` function, although this is not recommended unless you need to search through all the chunks in a region file. Instead, it is better to load only the chunks that you need into memory, which can be done via the `load_chunk` function, for example:
```
region.load_chunk(2, 8)
```
Note that if the chunk is not present in the region file, then nothing is changed.

## Reading/Modifying Chunks
Once a chunk is loaded into memory, we can access its NBT data by indexing the `RegionFile` instance with a tuple of 2 elements. For example; `region[(0, 0)]` would access the chunk data for chunk (0, 0) in the region file. This would then allow you to read and modify the `TAG_Compound` that contains all the data for the chunk (under the standard Minecraft [chunk format](https://minecraft.gamepedia.com/Chunk_format)). For example; the following would list the positions of all entities within the chunk that we loaded above:
```
chunk = region[(2, 8)]
for entity in chunk["Level"]["Entities"]:
    pos = entity["Pos"]
    print("(%.2f, %.2f, %.2f)" % (pos[0], pos[1], pos[2]))
```

It is also possible to iterate through all chunks that have been loaded into memory (if we were to load more chunks):
```
for x, z, chunk in region:
    data = chunk["Level"]
    print(data["xPos"], data["zPos"])
```

## Saving Chunks
Once you are done modifying the region file, you can save individual chunks using the `save_chunk` function, for example:
```
region.save_chunk(2, 8)
```

Alternatively, you can save all loaded chunks to the disk using the `save_all()` function.

You can also specify the type of compression that is used to compress the chunk in the region file (options are 'gzip', 'zlib', or 'none' for no compression). Minecraft uses 'zlib' for chunk compression by default, and there shouldn't be any good reason to change the compression type. However, it is made available for completion purposes:
```
region.save_chunk(2, 8, compression='gzip')
```

## Unloading Chunks
Note that none of the save methods will unload the chunks for memory (i.e. they will still persist in memory and can be read/modified). If you wish to unload a chunk from memory, then you can do so using the `unload_chunk` function:
```
region.unload_chunk(2, 8)
```

Similarly, as with loading and saving, you can use the `unload_all()` function to unload all loaded chunks from memory.

## Deleting Chunks
Chunks can be deleted from the world using the 'delete' function, for example:
```
region.delete_chunk(6, 4)
```

Note that this function purely operates on the actual region file located on the disk, and will therefore directly remove the chunk from the region file irrespective of whether or not the chunk had been previously loaded into memory. If the chunk was loaded into memory, then this function will **NOT** unload it from memory (you would need to manually unload it yourself).

## With-As Blocks
Similar to NBT files, you can also use Python's `with`-`as` structure with region files, for example:
```
import nbt, os

path = "world/region"
for file in os.listdir(path):
    with nbt.RegionFile(os.path.join(path, file)) as region:
        region.load_all()
        for x, z, chunk in region:
            tile_entities = chunk['Level']['TileEntities']
            for cmd_block in tile_entities[{'id': 'minecraft:command_block'}]:
                print(cmd_block['Command'])
```
This is typically better style as each `RegionFile` instance maintains a file pointer for the region file so long as the instance is alive, hence this contains the lifetime of the `RegionFile` instance entirely within the `with` block, thus reducing the change of having lingering open file pointers.