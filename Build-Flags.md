-----

## Build Flags

All build flags are defined in __wtengine/_globals/_defines.hpp__

#### WTE_TICKS_PER_SECOND
By default the engine will tick at 60 iterations a second.  You can change the rate using this build flag.  The value is a float.

#### WTE_BUILD_DEBUG
Build debug logging.

#### WTE_MAX_PLAYING_SAMPLES
Sets the maximum number of simultaneous playing samples.  Default is eight.

#### WTE_NO_MAGIC_PINK
By default the engine will use "magic pink" (RGB 255, 0, 255) for transparency.  Define this to disable the feature.
