GitHub Actions is used to perform continuous integration for the mle-parts project.

See https://github.com/magic-lantern-studio/mle-parts/actions.

The parts are built in the order that they need each other: props, media references, roles, sets, stages and actors. In each workflow that builds them, every part is a job that starts from the artifact of the part before, so all the parts of a run are built from the same commit and against each other.

## Continuous Integration Build (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-parts/actions/workflows/continuous-integration-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-parts/actions/workflows/continuous-integration-ubuntu-24.04.yml/badge.svg" alt="Continuous Integration Build (Ubuntu 24.04)"></a>

Workflow: [continuous-integration-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-parts/blob/master/.github/workflows/continuous-integration-ubuntu-24.04.yml)

Runs on every push to `master`, and can also be started manually. It builds the parts with CMake, for the rehearsal, inventor and runtime variants, in the Release and Debug configurations:

1. It builds Coin and SoXt from the Magic Lantern forks ([coin](https://github.com/magic-lantern-studio/coin) and [soxt](https://github.com/magic-lantern-studio/soxt)). They are cached until a fork changes.
2. It installs the props: the property header files and workprints.
3. It downloads the latest `mle-core-mlert-ubuntu-24.04-<type>` artifact into `$MLE_ROOT`. It contains the Runtime Engine and Core libraries and headers.
4. It builds and installs the media references, roles, sets, stages and actors.
5. It uploads `$MLE_ROOT` after each part, as the artifact `mle-parts-<part>-ubuntu-24.04-<type>` (`mle-parts-props-ubuntu-24.04` for the props). The actors artifact holds all the parts.

## Continuous Integration Build (Windows, Visual Studio 2022)

<a href="https://github.com/magic-lantern-studio/mle-parts/actions/workflows/continuous-integration-windows-msvc17.yml"><img src="https://github.com/magic-lantern-studio/mle-parts/actions/workflows/continuous-integration-windows-msvc17.yml/badge.svg" alt="Continuous Integration Build (Windows, Visual Studio 2022)"></a>

Workflow: [continuous-integration-windows-msvc17.yml](https://github.com/magic-lantern-studio/mle-parts/blob/master/.github/workflows/continuous-integration-windows-msvc17.yml)

Runs on every push to `master`, and can also be started manually. It builds the Release x64 libraries with the Visual Studio 2022 solutions:

1. It builds Coin and SoWin from the Magic Lantern forks ([coin](https://github.com/magic-lantern-studio/coin) and [sowin](https://github.com/magic-lantern-studio/sowin)), cached until a fork changes, and downloads FreeImage.
2. It packages the props into an installer, uploaded as the artifact `mle-parts-props-windows-Release`.
3. It downloads the latest `mle-core-mlert-windows-Release` artifact into `%MLE_ROOT%`.
4. It builds the media references, roles and sets in the `Release` (rehearsal) and `ReleaseRuntime` (runtime) configurations, and the stages and actors for rehearsal only.
5. It uploads `%MLE_ROOT%` after each of these parts, as the artifact `mle-parts-<part>-windows-Release`.

There is no Debug build, as the `mle-core-mlert` artifact has only Release libraries. The unit tests are not run on Windows.

## Unit Tests (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-parts/actions/workflows/unit-tests-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-parts/actions/workflows/unit-tests-ubuntu-24.04.yml/badge.svg" alt="Unit Tests (Ubuntu 24.04)"></a>

Workflow: [unit-tests-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-parts/blob/master/.github/workflows/unit-tests-ubuntu-24.04.yml)

Runs after a successful Ubuntu build, and can also be started manually. It tests each of the three variants in Release and Debug:

1. It downloads the `mle-parts-actors-ubuntu-24.04-<type>` artifact, and Coin and SoXt, of the build that started it (of the newest build, when started manually).
2. It builds the tests in `Parts/test/linux/libParts-test` with CMake, for one variant (`-DPARTS_FLAVOR=<variant>`).
3. It runs them with `ctest`, under Xvfb for the tests that need a display.

`<type>` is `Release` or `Debug`.

See [Unit Tests](Unit-Tests) for what the tests check and how to run them. To build on your own system, see [CMake Build Instructions](CMake-Build-Instructions) or [Windows Build Instructions](Windows-Build-Instructions).
