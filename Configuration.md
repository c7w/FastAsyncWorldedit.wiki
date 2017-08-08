FAWE works well out of the box, but configuration settings in the Limits and Queue Operation sections may be used to fine–tune FAWE for your server operation.  Refer to the following discussions as well as the comments in the Default Configuration file shown below.  

If you make setting changes and encounter problems with edit operations, return to the default setting values before additional fine–tuning attempts.  To reset the config.yml file, delete it and re–start the server or reload FAWE using the **`/fawe`** command.

## Asynchronous Operation

WorldEdit by itself tries to finish each edit operation completely in memory before placing any blocks.   WorldEdit also stores undo (history) blocks in memory, which increases memory requirements and with large edits, can cause the server to run out of memory and crash, or cause the edit to fail.  

FAWE provides most of its speed improvements by running each edit operation in a separate asynchronous thread.  And it starts placing blocks in the world as soon as they are available rather than waiting for the operation to complete.  This lets the overall edit finish much faster.  Also, since blocks are placed when available, they don’t fill up memory.  

FAWE may also be configured to store Undo (History) blocks on disk, which when used with the other improvements, enables FAWE to make nearly unlimited sized edits with minimal impact.  

## Limits Settings

These settings enable you to control the maximum WorldEdit block edit sizes for various groups of users.  The “default” section applies to non–admin users who do not have limit bypass enabled.  See **fawe.bypass** and **fawe.admin** permissions for more info.  

You can also define limits for specific groups and enable them using a permission node.  See comments in the default config file listing below.  

## Queue Settings

Settings in this section enable you to fine tune the asynchronous queue operation to affect memory use and editing speed.   

### Local Queues

FAWE runs each Edit command in a separate asynchronous thread from the main server thread, and queues blocks processed by the edit to a per player local queue.  

Inside the queue, the blocks are ordered by chunks, which enables FAWE to use more efficient chunk optimized algorithms to finally place (dispatch) the blocks into the world.   For example, WorldEdit used by itself, performs lighting and physics, and sends packets, for each block being changed.  FAWE on the other hand, using its queue of blocks grouped by chunks, can use more efficient chunk algorithms to place the blocks in the world.  

Local queues begin in the incomplete state when an edit starts.   When simple //set or //copy type commands queue blocks, the blocks are ready to be placed.  When other commands (e.g. //smooth and //deform) edit blocks, the blocks changed depend on the position of other blocks in the world, and related blocks may be changed multiple times.  (Typically all localized changes are complete within 64 chunks worth of block changes.)  

When the edit has completely finished, the local queue changes to the Complete state.  

### Global Queues

FAWE uses a global queue to actually place blocks from all active local queue edits.  The global queue prioritizes on insertion order, so older local queues have their blocks placed first.  Blocks on the global queue are placed in the world on the main server thread.  

FAWE always places blocks from the Completed local queues first.  AND, the list of completed local queues MUST be empty before blocks are placed from incomplete local queues.  

The global queue links to local queues for edits in progress.  (Internally this is implemented as two queues – one for the local queues that are completed, the other for local queues that are incomplete.)  

### Efficiency Improvements

FAWE also tries to improve efficiency by placing blocks from Incomplete queues when there are no completed queues ready.

* **target–size**  

FAWE uses **target–size** to regulate placing blocks from incomplete queues and also to ensure that there is a reasonable likelihood that the blocks to be placed are stable and not likely to be changed again.  

Some commands such as //smooth and //deform may not smooth or deform properly if they are dispatched while the command is still processing (though these usually don’t modify anywhere near 64 chunks).  The blocks changed depend on the position of other blocks in the world, and related blocks may be changed multiple times.  In this case, the likelihood that any particular block will be re–modified falls off after around 64 chunks worth of blocks have been queued.  This is not an issue with simple operations like //copy and //set, since those blocks are not changed multiple times.  

The global queue will start processing available blocks from still in–process edits if there are no completed local queues waiting to be placed AND there are target–size or more in–process edit chunks queued.  

This setting ensures that blocks from commands like //smooth and //deform are stable, and it also contributes to making sure that the global queue keeps placing available blocks rather than staying idle.   

The default **target–size** value is 64.  

Without **target–size**, running a huge edit with  /fastmode would normally cause the incomplete queue to fill up faster than the **max–wait–ms** setting could empty it.  

Reducing **target–size** may reduce performance for operations like //smooth and //deform, since time may be wasted re–changing blocks that have already been placed.  Also, since these commands depend on the position of other blocks, if the **target–size** is not large enough and blocks from incomplete queues are placed but may be changed later, the final result of blocks placed might be different than if the processing completed before any changes are placed.  This would result in the commands not performing properly.   So having a large enough **target–size** will avoid this problem.  

Increasing **target–size** is probably not helpful since most related changes occur in less than 64 chunks processing time.  ALSO if set very large, it would reduce FAWE’s ability to recover from very large edits that would potentially run the server out of memory.  

* **max–wait–ms**  

FAWE is most efficient when placing blocks from edits that have finished processing.  However, waiting till completion wastes time and fills memory, therefore, this setting is used to try to keep dispatching blocks from the global queue rather than letting it sit idle while edits haven’t finished but blocks are available to place.  

The global queue will start placing blocks from still-processing edits if there are no blocks from completed local queues waiting to be placed AND the global queue remains idle for **max–wait–ms** milliseconds or more.  

The **max–wait–ms** setting also serves as a time–out for chunk load problems.  Chunks normally load in much less than a second, so the default **max–wait–ms** value of 1000 ms avoids having edits freeze on chunk load errors.  

Increase it if chunks fail to load in time.  

## Default Configuration File  

The default configuration file is shown below.  Note that the initial config file is created without the comments.  

```YML
# These first 4 aren't configurable
issues: "https://github.com/boy0001/FastAsyncWorldedit/issues"
wiki: "https://github.com/boy0001/FastAsyncWorldedit/wiki/"
version: "1.10.0"
platform: "bukkit"
# Send anonymous usage statistics to MCStats.org
metrics: true
# If fawe should try to prevent server crashes
crash-mitigation: true
# Set true to enable WorldEdit restrictions per region (e.g. PlotSquared or WorldGuard).
# To be allowed to WorldEdit in a region, users need the appropriate
# fawe.<plugin>  permission. See the Permissions page for supported region plugins.
region-restrictions: true
# FAWE will start cancelling non-admin edits if used-memory % exceeds
# this value.  Effects anyone who doesn't have bypass enabled
# (e.g.  /wea , or fastmode //fast , or fawe.bypass permission ).
max-memory-percent: 95

lighting:
  # If chunk lighting should be done asynchronously
  async: true
  # If all lighting should be fixed in a chunk that is edited
  fix-all: true

clipboard:
  use-disk: false
  delete-after-days: 1

# Generic tick limiter (not necessarily WorldEdit related, but still useful)
tick-limiter:
  # Max physics per tick
  physics: 5000
  # Max item spawns per tick
  items: 0

extent:
  # Don't bug console when these plugins slow down WorldEdit operations
  allowed-plugins: []
  # Disable the messages completely
  debug: true

web:
  # I am already hosting a web interface for you here
  url: "http://empcraft.com/fawe/"

queue:
  # If no blocks from completed edits are queued, and if the global queue has more available 
  # chunks to place from still-processing edits than the target size setting, it will begin
  # placing available blocks from edits still in the preprocessing stage.
  target-size: 64
  # This should equal the number of processors you have
  parallel-threads: 1
  # The time in milliseconds that the global queue can be idle before it is forced to start
  # on edits which are still in the preprocessing stage.
  max-wait-ms: 0
  # Increase or decrease queue intensity (0 = balance of performance / stability)
  # Should not need to change this.  Increasing it (positive value) too high 
  # will probably cause the server to freeze, and decreasing it (negative value)
  # may reduce load on the server but should not be necessary.
  extra-time-ms: 0
  # Discard edits which have been idle for a certain amount of time (ms) (e.g. a plugin creates
  # an EditSession but never does anything with it).
  discard-after-ms: 100
  progress:
    # Display constant titles about the progress of a user's edit
    display: false
    # How often edit progress is displayed
    interval: 1

history:
  # Should history be saved on disk:
  #  - Frees up a lot of memory
  #  - Persists restarts
  #  - Unlimited undo
  #  - Enables the rollback command
  use-disk: false
  # Record history with dispatching:
  #  - Faster as it avoids duplicate block checks
  #  - Worse compression since dispatch order is different
  combine-stages: false
  # Higher compression reduces the size of history at the expense of CPU
  # 0 = Uncompressed byte array
  # 1 = 1 pass fast compressor (default)
  # 2 = 2 x fast
  # 3 = 3 x fast
  # 4 = 1 x medium, 1 x fast
  # 5 = 1 x medium, 2 x fast
  # 6 = 1 x medium, 3 x fast
  # 7 = 1 x high, 1 x medium, 1 x fast
  # 8 = 1 x high, 1 x medium, 2 x fast
  # 9 = 1 x high, 1 x medium, 3 x fast
  # NOTE: If using disk, do some compression as smaller files save faster
  compression-level: 0
  # The buffer size for compression:
  #  - Larger = better ratio but uses more upfront memory
  buffer-size: 531441
  # The maximum time in milliseconds to wait for a chunk to load for an edit.
  #  (50ms = 1 server tick, 0 = Fastest).
  #  The default value of 100 should be safe for most cases.
  # 
  # Actions which require loaded chunks (e.g. copy) which do not load in time
  #  will use the last chunk as filler, which may appear as bands of duplicated blocks.
  # Actions usually wait about 25-50ms for the chunk to load, more if the server is lagging.
  # A value of 100ms does not force it to wait 100ms if the chunk loads in 10ms.
  # 
  # This value is a timeout in case a chunk is never going to load (for whatever odd reason).
  # If the action times out, the operation continues by using the previous chunk as filler,
  #  and displaying an error message.  In this case, either copy a smaller section,
  #  or increase chunk-wait-ms.
  # A value of 0 is faster simply because it doesn't bother loading the chunks or waiting.
  chunk-wait-ms: 100
  # Delete history on disk after a number of days
  delete-after-days: 7
  # Delete history in memory on logout (does not effect disk)
  delete-on-logout: true
  # If history should be enabled by default for plugins using WorldEdit:
  #  - It is faster to have disabled
  #  - Use of the FAWE API will not be effected
  enable-for-console: true

# The "default" limit group affects those without a specific limit permission.
# To grant someone different limits, copy the default limits group
# and give it a different name (e.g. newbie). Then give the user the limit 
# permission node with that limit name (e.g. fawe.limit.newbie  )
limits:
  default:
    # Max number of block changes (e.g. by `//set stone`).
    max-changes: 50000000
    # Max number of blocks checked (e.g. `//count stone` which doesn't change blocks)
    max-checks: 50000000
    # Number of times a change can fail (e.g. if the player can't access that region)
    max-fails: 50000000
    # Allowed brush iterations (e.g. `//brush smooth`)
    max-iterations: 1000
    # Max allowed entities (e.g. cows)
    max-entities: 1337
    # Blockstates include Banner, Beacon, BrewingStand, Chest, CommandBlock, 
    # CreatureSpawner, Dispenser, Dropper, EndGateway, Furnace, Hopper, Jukebox, 
    # NoteBlock, Sign, Skull, Structure
    max-blockstates: 1337
```