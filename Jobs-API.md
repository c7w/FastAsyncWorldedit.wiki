Something sorta exists resembling a Job API.

### [SetQueue](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/util/SetQueue.java)
This class is a queue of local queues. Each local queue is a queue of chunk changes, and may have an associated EditSession which may have an associated player. 

The SetQueue will track active and inactive queues:
```Java
// Active queues are finished queuing
Collection<FaweQueue> active = SetQueue.IMP.getActiveQueues();
// Inactive queues may still be queueing chunk changes or doing something
Collection<FaweQueue> inactive = SetQueue.IMP.getInactiveQueues();
Collection<FaweQueue> all = SetQueue.IMP.getAllQueues();
```

### Example: Getting the queued blocks for a player!
You can get the EditSessions currently running for a player: 
[`FawePlayer#getTrackedSessions`](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/object/FawePlayer.java#L443).    
From each EditSession you can get the changed blocks: [`EditSession#getLimitUsed`](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/sk89q/worldedit/EditSession.java#L327), though this does not necessarily correspond to the current blocks in the queue (as the queue empties as it's dispatching.

Or from the FaweQueue ([`EditSession#getQueue`](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/sk89q/worldedit/EditSession.java#L417)), you can get the active chunks: [`FaweQueue#getFaweChunks`](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/object/FaweQueue.java#L137), then each active chunk can be cast to a [`CharFaweChunk`](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/example/CharFaweChunk.java) and use [`CharFaweChunk#getTotalCount`](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/example/CharFaweChunk.java#L86)

### Cancel an edit
Simply use [`EditSession#cancel`](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/sk89q/worldedit/EditSession.java#L365) after obtaining the correct EditSession.

