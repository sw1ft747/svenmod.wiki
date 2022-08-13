# Setting a Visual Studio Project (Windows only)

This page shows how to link your project with SvenMod.

First of all, you must have already a created project.

## 1. SvenMod Installation

Clone or download the repository and place it in the folder svenmod (create it) of your project's .

You can clone the repo via git:
`git clone --recurse-submodules https://github.com/sw1ft747/svenmod.git`

Also, you can just add SvenMod as a submodule:
`git submodule add --name svenmod https://github.com/sw1ft747/svenmod.git svenmod`

## 2. Additional Include Directories

In Properties of your solution go to this directory:
`C/C++ > General`

Add in the field `Additional Include Directories` the directory `svenmod\public`. The directory is the only one that you will use.

## 3. Linking Libraries

In Properties of your solution go to this directory:
`Linker > General`

Add in the field `Additional Library Directories` the directory `svenmod\lib\public`. Your plugin will use library `svenmod.lib` from this directory to get access to SvenMod's API, also you will be able to use static libraries to use certain header files.

After that, go to this directory:
`Linker > Input`

Add in the field `Additional Dependencies` the libraries below:
`
svenmod.lib
common.lib
convar.lib
interface.lib
`

Note: you may not use the libraries `common.lib convar.lib interface.lib`, but then you need to add these source files to your project:
`
svenmod/shared/convar.cpp
svenmod/shared/features.cpp
svenmod/shared/global_ifaces.cpp
svenmod/shared/interface.cpp
svenmod/shared/messagebuffer.cpp
svenmod/shared/sys.cpp
`

## 4. Additional Preprocessor Definitions

Using preprocessor definitions you can enable some things from the code:

- Assert messages, see `public/dbg.h` ( Definition: `DBG_ASSERT` )
- Assert fatal messages ( Definition: `DBG_ASSERT_FATAL` )

To add the definitions, go to this directory:
`C/C++ > Preprocessor`

Add in the field `Preprocessor Definitions` the definitions you want to add.

Optional (probably): add macro `_CRT_SECURE_NO_WARNINGS` and `_CRT_NONSTDC_NO_DEPRECATE`

## 5. Done

Now you can move on to creating your plugin.