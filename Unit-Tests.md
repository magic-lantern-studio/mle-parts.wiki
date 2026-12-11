The unit tests of the Magic Lantern **parts**, the roles, sets, stage, media references and actors of [mle-parts](https://github.com/magic-lantern-studio/mle-parts), are in the "_Parts/test/linux/libParts-test_" directory. They use [Google Test](https://github.com/google/googletest) and run on the Linux platform. The test plan is "_Parts/test/doc/mle-parts-Test-Plan.docx_".

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using Makefile.tests](#using-makefiletests)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The parts are built for three flavors, each installed in its own directory under "_$MLE_ROOT/lib_": **runtime** (Digital Playprint), **rehearsal** and **inventor** (Digital Workprint). The tests are built for one flavor and one build type (Release or Debug) at a time, so there are six test builds. Each build is one test program, _exampleProgram_, that loads the parts and the Core libraries, together with Coin, SoXt and Google Test. Each Google Test case is registered with ctest under its own name, so a failure names the case that failed and `ctest -R` selects cases.

The number of tests is the same in a Release and in a Debug build:

| Flavor | Tests | Of which need a display |
|--------|------:|------------------------:|
| runtime | 96 | 9 |
| rehearsal | 120 | 19 |
| inventor | 111 | 11 |

The tests that need a display have `Display` in the name of their fixture (they create the stage, which needs an X server). The following table gives the number of tests of each area, for the runtime, rehearsal and Inventor flavors.

| Area | Tests (runtime / rehearsal / inventor) | Source | What it checks |
|------|-----------------------:|--------|----------------|
| Part modules | 24 / 24 / 24 | _testModules.cxx_ (`PartModuleTest`) | each of the 12 part classes (the roles _Mle3dRole_ and _Mle2dImgRole_, the media references _Mle3dColorMapMediaRef_, _Mle3dModelMediaRef_, _Mle3dTextureMapMediaRef_ and _MleImageMediaRef_, the sets _Mle3dSet_ and _Mle2dSet_, the stage _MleIvStage_, and the actors _Mle2dImgActor_, _Mle3dCameraActor_ and _MleEscapeActor_) has a library that loads. In the runtime flavor, the constructor of the class (`_mlCreate<class>`) is in its library; in the others, the class is loaded by its name |
| Media references | 18 / 19 / 19 | _testMediaRefs.cxx_ (`MediaRefTest`) | the media references read their media: an image is read, an empty or truncated file is not, a reference with no converter reads nothing; a model is read, one that is not there or is truncated is not, and a model reference with no entries reads nothing; a color map reference reads nothing |
| Carriers | 14 / 22 / 23 | _testCarriers.cxx_ (`CarrierTest`, `CameraCarrierTest`, `MediaCarrierTest`) | the property carriers: a transform is set on the transform of the role (and not on no role), a new role has the identity transform, no model is set with no media; the position, the clipping planes and the field of view of the camera are set and read back, and nothing is done to no set; and, in the rehearsal and Inventor flavors, the media carriers (for example, a model replaces the model before) |
| Image role | 7 / 11 / 11 | _testImageRole.cxx_ (`ImageRoleTest`, `ImageRoleWorkprintTest`) | `Mle2dImgRole`: a role not in a set is deleted, an image that is not read leaves the role as it was, the screen location moves the bounds of the image, and an image loaded again does not grow the heap. In the rehearsal and Inventor flavors, the same for an image that is a media reference of the workprint, loaded by name |
| 3D role | 16 / 17 / 16 | _testRole3d.cxx_ (`Role3dTest`, `Role3dNodeTypeTest`) | `Mle3dRole`: the scene graph of the role is a separator whose first child is a transform (for each type of node: transform, camera, light, geometry, bounding box, clipping plane and an unknown type); the role holds a reference to its root, a child is added under its parent and a deleted child is removed, a role is attached to a set (or to another role) and is removed when it is deleted, a role is deleted after its set, a new node type gives a new root in the place of the old one without growth of the heap, and the role is in the pick registry until it is deleted |
| 3D set | 11 / 17 / 12 | _testSet3d.cxx_ (`Set3dTest`, `Set3dDisplayTest`, `Set3dModelDisplayTest`) | `Mle3dSet`: the set holds its root with a switch over two cameras, the camera is set and read back, an aspect of zero is the aspect of the stage, a role is deleted after its set, and the set gives its functions to the tools. With a display: a deleted set is taken off the stage, the set is of its interfaces, a screen point is projected in front of the camera, and (rehearsal) a screen point is intersected with a model again and again without growth of the heap |
| 2D set | 6 / 10 / 6 | _testSet2d.cxx_ (`Set2dDisplayTest`, with a display) | `Mle2dSet`: a new set has the size of the stage and its bounds are those of the stage, the roles are drawn in order, a role that was not attached is deleted, and actors are pushed down and popped up |

The tests find the test media ("_Parts/test/linux/libParts-test/media_") and the parts by the full path of the source and library directories, so they can run from any directory.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| A C++17 compiler (GCC or Clang) and `make` | | building the tests (`build-essential` on Ubuntu) |
| CMake | 3.10 or greater | configuring the build, and ctest |
| Google Test | | the test framework (`libgtest-dev` on Ubuntu) |
| POSIX threads and `libdl` | | linked by the tests (part of the C library on Linux) |
| **Coin** and **SoXt** (add their install directories to `CMAKE_PREFIX_PATH`) | | the Inventor scene graph and its X toolkit; see the [CMake Build Instructions](CMake-Build-Instructions) for building them |
| FreeImage, Xt, Motif and X11 development files | | linked by the tests (`libfreeimage-dev`, `libxt-dev`, `libmotif-dev`, `libx11-dev`; CI also installs `freeglut3-dev`, `libxmu-dev`, `libxi-dev` and `libxpm-dev`) |
| A display (or `xvfb`) | | the tests with `Display` in the name create the stage |
| **libmlert** of the flavor, in "_$MLE\_ROOT/lib/\<flavor\>_" | Release or Debug | the Runtime Engine that the parts are built on |
| **libdwp**, **libmlmath** and **libmlutil** in "_$MLE\_ROOT/lib_" | the same build type | needed by all flavors |
| **libdpp** and **libplayprint** in "_$MLE\_ROOT/lib_" | the same build type | needed by the runtime flavor only |
| The parts, installed in "_$MLE\_ROOT/lib/\<flavor\>_" | the same build type | the libraries under test: _Mle3dRole_, _Mle2dRole_, _Mle2dImgRole_, the media references, _Mle3dSet_, _Mle2dSet_ and _MleIvStage_ (which the tests link), and the actors _Mle2dImgActor_, _Mle3dCameraActor_ and _MleEscapeActor_ (which they load) |

On Ubuntu, install the tools and the libraries with:
~~~~
$ sudo apt-get install build-essential cmake libgtest-dev freeglut3-dev libfreeimage-dev \
    libx11-dev libxt-dev libxmu-dev libxi-dev libxpm-dev libmotif-dev xvfb
~~~~

If Google Test is not packaged for your system, or is in a place that CMake does not search, build it from source and add its install directory to `CMAKE_PREFIX_PATH`. See [Setting up Google Test](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform#setting-up-google-test).

The environment variable **MLE_ROOT** names the directory where the libraries and the parts are installed. If it is not set, the build uses "_/opt/MagicLantern_". The configuration stops with an error naming what it cannot find: a Core library, Coin, SoXt, FreeImage, Motif or Xt, or one of the parts. Build and install the Core libraries, the Runtime Engine and then the parts first, in the build type that you want to test and in the [build order](CMake-Build-Instructions#build-order) of the parts: props, media references, roles, sets, stages and actors.

>[!Important]
> The tests that create the stage need a display. Without one (and without `xvfb-run`), they **fail**; they are not skipped: 9 tests of the runtime flavor, 19 of the rehearsal flavor and 11 of the Inventor flavor. Run `ctest -E Display` to leave them out.

# Run the Tests Locally

The tests are built in a build directory of their own, for one flavor and one build type. The build type of the tests chooses the libraries that they are linked with: a Release build is linked with the Release libraries, and a Debug build with the libraries with the postfix `d`. Use the same build type for all of the libraries, the parts and the tests: the Debug build of the tests defines `MLE_DEBUG`, which changes the layout of some classes of the libraries.

## Using Makefile.tests

From "_$MLE_HOME/build/linux_", with the [Makefile.tests](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests) of mle-core-env, which runs ctest with `xvfb-run` when it is installed:
~~~~
$ make -f Makefile.tests parts-test          # build all flavors, in Release and Debug
$ make -f Makefile.tests parts-test_check    # build and run all of them
$ make -f Makefile.tests parts-test_clobber  # remove the build folders
~~~~

To run one flavor, use `parts-test_<flavor>`, `parts-test_<flavor>_check` and `parts-test_<flavor>_clobber`, and add `_release` or `_debug` for one build type, for example:
~~~~
$ make -f Makefile.tests parts-test_rehearsal_check_release
~~~~

The build folders, "_libParts-test\_\<flavor\>\_release_" and "_libParts-test\_\<flavor\>\_debug_", are made in "_$MLE\_HOME/Parts/test/linux_".

## Using CMake

From the directory of the repository, with `MLE_ROOT` set, and the directories of Coin and SoXt (`COIN_ROOT` and `SOXT_ROOT`) in the prefix path:
~~~~
$ cmake -S Parts/test/linux/libParts-test -B build/test \
    -DPARTS_FLAVOR=rehearsal \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$COIN_ROOT;$SOXT_ROOT"
$ cmake --build build/test --parallel 4
$ xvfb-run -a ctest --test-dir build/test --output-on-failure
~~~~

`PARTS_FLAVOR` is `rehearsal` (the default), `runtime` or `inventor`. Separate the directories of the prefix path with a semicolon. Use `-DCMAKE_BUILD_TYPE=Release` for the Release libraries. The `-S` and `-B` options need CMake 3.13, and `ctest --test-dir` needs CMake 3.20 (in an older version, run `ctest` in the build directory). A successful run takes a few seconds and ends with, for example (the rehearsal flavor):
~~~~
100% tests passed, 0 tests failed out of 120
~~~~

## Running a Subset of the Tests

Each case is a ctest test, so select them by name:
~~~~
$ cd build/test
$ ctest -E Display                        # everything but the tests that need a display
$ ctest -R Display                        # only the tests that need a display
$ ctest -R "MediaRefTest|CarrierTest" -N  # list the tests without running them
~~~~

Or run _exampleProgram_ with a Google Test filter. It needs `MLE_ROOT`, and the libraries of the flavor, Coin and SoXt in the library path:
~~~~
$ export MLE_ROOT=/opt/MagicLantern
$ export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib:$COIN_ROOT/lib:$SOXT_ROOT/lib
$ ./exampleProgram --gtest_list_tests
$ ./exampleProgram --gtest_filter='MediaRefTest.*'
~~~~

# Continuous Integration

The [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-parts/actions/workflows/unit-tests-ubuntu-24.04.yml) workflow runs after the [Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-parts/actions/workflows/continuous-integration-ubuntu-24.04.yml) workflow succeeds, for the same commit (it can also be started by hand). It runs once for each flavor and build type (six jobs): it installs the build tools, `libgtest-dev`, the X11, Motif and FreeImage development files and `xvfb`; downloads what the build made (the artifact `mle-parts-actors-ubuntu-24.04-Release` or `-Debug`, which has the Core libraries and all the parts, and `coin-soxt-ubuntu-24.04`); builds the tests; and runs `xvfb-run -a ctest`, as in [Using CMake](#using-cmake). See also [Continuous Integration](Continuous-Integration). The tests are not run on Windows.
