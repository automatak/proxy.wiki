# Components  

The proxy consists of several components described here to aid with the elfbac integration.

## build and linking

The cmake based build links together several static libraries to create the "proxyd" executable.

* **libhammer** - This is the core parser library. It is currently built and installed separately using its own build system.
* **libdnp3hammer** - The dnp3 parser that uses and extends libhammer to implement a full dissector for the protocol.
* **libproxy** - This library implements the logic of the proxy, mainly network code. It coordinates calls to active parser plugin and the system networking APIs.
* **proxyd** - The entry point does little other than read the command line options and inject the selected parser plugin.
