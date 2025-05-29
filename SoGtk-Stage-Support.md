Support for the Inventor SoGtk GUI toolkit has been added for the **MleIvStage** component.

>[! Information]
> Currently only GTK+ v2.24.33 is supported on the Ubuntu 22.04 LTS 64-bit platform. Work is in progress to support GTK+ v3.x.

# Dependencies

The GTK+ _MleIvStage_ implementation has the following dependencies:

* [Coin 4.0](https://github.com/magic-lantern-studio/sogtk)
* [SoGtk v0.1.0](https://github.com/magic-lantern-studio/sogtk)
* [Magic Lantern SDK](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform)

## Coin 4.0

Build and installation instructions can be found on the [Coin project wiki](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Linux).

## SoGtk 0.1.0

Build and installation instructions can be found on the [SoGtk project wiki](https://github.com/magic-lantern-studio/sogtk/wiki/SoGtk-Build-Environment).

## Magic Lantern SDK

Build and installation instructions for the Magic Lantern SDK components can be found on the [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform) wiki.

# Run CMake

Use _cmake_ to generate a build environment with UNIX Makefiles.

~~~~~
cd $MLE_HOME/Parts/stages/inventor/build/gtk
cmake -Hivstage_runtime -Bivstage_runtime_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[! Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**.
