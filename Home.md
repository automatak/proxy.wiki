# Components  

The proxy consists of several components described here to aid with the elfbac integration.

## build and linking

The cmake based build links together several static libraries to create the "proxyd" executable.

* **libhammer** - This is the core parser library. It is currently built and installed separately using its own build system.
* **libdnp3hammer** - The dnp3 parser that uses and extends libhammer to implement a full dissector for the protocol.
* **libproxy** - This library implements the logic of the proxy, mainly network code. It coordinates calls to active parser plugin and the system networking APIs.
* **proxyd** - The entry point does little other than read the command line options and inject the selected parser plugin.

## hammer and dnp3hammer

These two libraries can more or less be considered to have the same permissions. They allocate their own memory during [global initialization](https://github.com/pesco/dnp3/blob/fcd9b96fe45d9e123733bd46f5e4c73f55b03b7f/include/dnp3hammer.h#L590) and they should be the only module capable of touching this memory.

After initialization, user code (in this case the proxy) [creates](https://github.com/pesco/dnp3/blob/fcd9b96fe45d9e123733bd46f5e4c73f55b03b7f/include/dnp3hammer.h#L595) one or more dissector instances.