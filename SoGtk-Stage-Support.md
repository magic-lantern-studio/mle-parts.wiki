Support for the Inventor SoGtk GUI toolkit has been added for the **MleIvStage** component.

>[!Note]
> Currently only GTK+ v2.24.33 is supported on the Ubuntu 22.04 LTS 64-bit Linux platform. Work is in progress to support GTK+ v3.x.

# Dependencies

The GTK+ _MleIvStage_ implementation has the following dependencies:

* [Coin 4.0](https://github.com/magic-lantern-studio/sogtk)
* [SoGtk v0.1.0](https://github.com/magic-lantern-studio/sogtk)
* [Magic Lantern SDK](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform)

## Coin 4.0

Build and installation instructions can be found on the [Coin project](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Linux) wiki.

## SoGtk 0.1.0

Build and installation instructions can be found on the [SoGtk project](https://github.com/magic-lantern-studio/sogtk/wiki/SoGtk-Build-Environment) wiki.

## Magic Lantern SDK

Build and installation instructions for the Magic Lantern SDK components can be found on the [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform) wiki.

# Run CMake

The GTK+ MleIvStage build environment uses **cmake**. It will check for the Coin, SoGtk and Magic Lantern SDK dependencies.

To generate a build environment with UNIX Makefiles do the following:

~~~~~
cd $MLE_HOME/Parts/stages/inventor/build/gtk
cmake -Hivstage_runtime -Bivstage_runtime_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**.

## Eclipse IDE Support

Project files for the Eclipse IDE can be generated using cmake. Replace the above -G option with -G "Eclipse CDT4 - Unix Makefiles". For example

~~~~~
cmake -Hivstage_runtime -Bivstage_runtime_build -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

This will generate _.project_ and ._cproject_ files for the Eclipse IDE. To use, import the Eclipse project now located in the _ivstage_runtime_build_ directory. If successful you should see the following project in the "_Project Explorer_":

![MleIvStage-Release Eclipse IDE CMake Project](https://github.com/magic-lantern-studio/mle-parts/blob/master/Parts/stages/inventor/doc/Eclipse-IDE_CMake_MleIvStage-Release_Project_202050530.png)

# Build MleIvStage

Build the MleIvStage library, **MleIvStage.so**:

~~~~~
cd ivstage_runtime_build
make
~~~~~

# Install MleIvstage

To install the library, header files and documentation, do the following:

~~~~~
make install
~~~~~

The library will be installed in _$MLE_ROOT/lib/mle/runtime_. The header files will be installed in the _$MLE_ROOT/include/mle_ directory. HTML pages are populated in the _$MLE_ROOT/doc/parts/html_ directory. The manual pages are installed into _$MLE_ROOT/doc/parts/man_.

# Resources

* [How to configure a C/C++ project with Eclipse and CMake](https://jvgomez.github.io/pages/how-to-configure-a-cc-project-with-eclipse-and-cmake.html)