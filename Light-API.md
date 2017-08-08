The relates to the [FaweQueue](https://github.com/boy0001/FastAsyncWorldedit/wiki/FaweQueue)

### Getting the NMS queue
```Java
boolean autoQueue = false;
NMSMappedFaweQueue nmsQueue = (NMSMappedFaweQueue) SetQueue.IMP.getNewQueue("worldName", true, autoQueue);
```

Relevant methods
 - relight(int x, int y, int z)
 - relightBlock(int x, int y, int z)
 - relightSky(int x, int y, int z)
 - setSkyLight(int x, int y, int z, int value)
 - setBlockLight(int x, int y, int z, int value)

Relevant classes:
 - [FaweQueue](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/object/FaweQueue.java)
 - [MappedFaweQueue](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/example/MappedFaweQueue.java)
 - [NMSMappedFaweQueue](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/example/NMSMappedFaweQueue.java)