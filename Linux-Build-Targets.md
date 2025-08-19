This page encapsulates the build targets for the Linux platform. It includes Makefile targets for Magic Lantern parts, including Actors, Roles, Media References, Sets and Stages.

The top-level Makefile for Linux can be found in the directory, _$MLE_HOME/build/linux_.

## Table of Contents

* [Make Instructions](#make-instructions)
* [Role Targets](#role-targets)
  * [Role rehearsal Targets](#role-rehearsal-targets)
  * [Role runtime Targets](#role-runtime-targets)
  * [Role inventor Targets](#role-inventor-targets)
* [Mediaref Targets](#mediaref-targets)
  * [Mediaref rehearsal Targets](#mediaref-rehearsal-targets)
  * [Mediaref runtime Targets](#mediaref-runtime-targets)
  * [Mediaref inventor Targets](#mediaref-inventor-targets)
* [Set Targets](#set-targets)
  * [Set rehearsal Targets](#set-rehearsal-targets)
  * [Set runtime Targets](#set-runtime-targets)
  * [Set inventor Targets](#set-inventor-targets)
* [Stage Targets](#stage-targets)
  * [Stage rehearsal Targets](#stage-rehearsal-targets)
  * [Stage runtime Targets](#stage-runtime-targets)
  * [Stage inventor Targets](#stage-inventor-targets)
* [Actor Targets](#actor-targets)
  * [Actor rehearsal Targets](#actor-rehearsal-targets)
  * [Actor runtime Targets](#actor-runtime-targets)
  * [Actor inventor Targets](#actor-inventor-targets)

# Make Instructions

Use the following:

~~~~~
make <target>
~~~~~

where **\<target\>** is one of the supported targets listed below. For example

~~~~~
make roles
~~~~~

* * *

# Role Targets

Currently there is a single Makefile target for building the Magic Lantern roles for multiple Magic Lantern mastering targets: _rehearsal_, _inventor_, and _runtime_.

## Role rehearsal Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**roles_rehearsal**_ | libivroles.so, libivroles.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-rehearsal/ivroles/.libs | **Build the libivroles library** |
| | Mle2dRole.so, Mle2dRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-rehearsal/MleIv2dRole/.libs | **Build the Mle2dRole library** |
| | Mle2dImageRole.so, Mle2dImageRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-rehearsal/MleIv2dImgRole/.libs | **Build the Mle2dImageRole library** |
| | Mle3dRole.so, Mle3dRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-rehearsal/MleIv3dRole/.libs | **Build the Mle3dRole library** |
| _**roles_rehearsal_clean**_ | | | **Clean the libroles artifacts from the build** |
| _**roles_rehearsal_install**_ | libivroles.so, libivroles.a | $MLE_ROOT/lib | **Install the libivroles library into $MLE_ROOT** |
| | Mle2dRole.so, Mle2dRole.a | $MLE_ROOT/lib/rehearsal | **Install the Mle2dRole library into $MLE_ROOT** |
| | Mle2dImageRole.so, Mle2dImageRole.a | $MLE_ROOT/lib/rehearsal | **Install the Mle2dImageRole library into $MLE_ROOT** |
| | Mle3dRole.so, Mle3dRole.a | $MLE_ROOT/lib/rehearsal | **Install the Mle3dRole library into $MLE_ROOT** |
| _**roles_inventor_uninstall**_ | | | **Uninstall the libivroles library from $MLE_ROOT** |

## Role runtime Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**roles_runtime**_ | libivroles.so, libivroles.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-runtime/ivroles/.libs | **Build the libivroles library** |
| | Mle2dRole.so, Mle2dRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-runtime/MleIv2dRole/.libs | **Build the Mle2dRole library** |
| | Mle2dImageRole.so, Mle2dImageRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-runtime/MleIv2dImageRole/.libs | **Build the Mle2dImageRole library** |
| | Mle3dRole.so, Mle3dRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-runtime/MleIv3dRole/.libs | **Build the Mle3dRole library** |
| _**roles_runtime_clean**_ | | | **Clean the libroles artifacts from the build** |
| _**roles_runtime_install**_ | libivroles.so, libivroles.a | $MLE_ROOT/lib | **Install the libivroles library into $MLE_ROOT** |
| | Mle2dRole.so, Mle2dRole.a | $MLE_ROOT/lib/runtime | **Install the Mle2dRole library into $MLE_ROOT** |
| | Mle2dImageRole.so, Mle2dImageRole.a | $MLE_ROOT/lib/runtime | **Install the Mle2dImageRole library into $MLE_ROOT** |
| | Mle3dRole.so, Mle3dRole.a | $MLE_ROOT/lib/runtime | **Install the Mle3dRole library into $MLE_ROOT** |
| _**roles_runtime_uninstall**_ | | | **Uninstall the libivroles library from $MLE_ROOT** |

## Role inventor Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**roles_inventor**_ | libivroles.so, libivroles.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-inventor/MleIv2dRole/.libs	/ivroles/.libs | **Build the libivroles library** |
| | Mle2dRole.so, Mle2dRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/MleIv2dRole/inventor/.libs | **Build the Mle2dRole library** |
| | Mle2dImageRole.so, Mle2dImageRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-inventor/MleIv2dImageRole/.libs | **Build the Mle2dImageRole library** |
| | Mle3dRole.so, Mle3dRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivrole-inventor/MleIv3dRole/.libs | **Build the Mle3dRole library** |
| _**roles_inventor_clean**_ | | | **Clean the libroles artifacts from the build** |
| _**roles_inventor_install**_ | libivroles.so, libivroles.a | $MLE_ROOT/lib | **Install the libivroles library into $MLE_ROOT** |
| | Mle2dRole.so, Mle2dRole.a | $MLE_ROOT/lib/inventor | **Install the Mle2dRole library into $MLE_ROOT** |
| | Mle2dImageRole.so, Mle2dImageRole.a | $MLE_ROOT/lib/inventor | **Install the Mle2dImageRole library into $MLE_ROOT** |
| | Mle3dRole.so, Mle3dRole.a | $MLE_ROOT/lib/inventor | **Install the Mle3dRole library into $MLE_ROOT** |
| _**roles_inventor_uninstall**_ | | | **Uninstall the libivroles library from $MLE_ROOT** |

* * *

# Mediaref Targets

Currently there is a single Makefile target for building the Magic Lantern mediarefs for multiple Magic Lantern mastering targets: _rehearsal_, _inventor_, and _runtime_.

## Mediaref rehearsal Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**mediarefs_rehearsal**_ | Mle2dImageMediaref.so, Mle2dImageMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-rehearsal/Mle2dImageMediaref/.libs | **Build the Mle2dImageMediaref library** |
| | Mle3dColorMapMediaref.so, Mle3dColorMapMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-rehearsal/Mle3dColorMapMediaref/.libs | **Build the Mle3dColorMapMediaref library** |
| | Mle3dModelMediaref.so, Mle3dModelMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-rehearsal/Mle3dModelMediaref/.libs | **Build the Mle3dModelMediaref library** |
| | Mle3dTextureMapMediaref.so, Mle3dTextureMapMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-rehearsal/Mle3dTextureMapMediaref/.libs | **Build the Mle3dTextureMapMediaref library** |
| _**mediarefs_rehearsal_clean**_ | | | **Clean the mediaref artifacts from the build** |
| _**mediarefs_rehearsal_install**_ | Mle2dImageMediaref.so, Mle2dImageMediaref.a | $MLE_ROOT/lib/rehearsal | **Install the Mle2dImageMediaref library into $MLE_ROOT** |
| | Mle3dColorMapMediaRef.so, Mle3dColorMapMeiaRef.a | $MLE_ROOT/lib/rehearsal | **Install the Mle3dColorMapMediaref library into $MLE_ROOT** |
| | Mle3dModel.so, Mle3dModel.a | $MLE_ROOT/lib/rehearsal | **Install the Mle3dModel library into $MLE_ROOT** |
| | Mle3dTextureMapMediaRef.so, Mle3dTextureMapMeiaRef.a | $MLE_ROOT/lib/rehearsal | **Install the Mle3dTextureMapMediaref library into $MLE_ROOT** |
| _**mediarefs_rehearsal_uninstall**_ | | | **Uninstall the mediaref libraries from $MLE_ROOT** |

## Mediaref runtime Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**mediarefs_runtime**_ | Mle2dImageMediaref.so, Mle2dImageMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-runtime/Mle2dImageMediaref/.libs | **Build the Mle2dImageMediaref library** |
| | Mle3dColorMapMediaref.so, Mle3dColorMapMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-runtime/Mle3dColorMapMediaref/.libs | **Build the Mle3dColorMapMediaref library** |
| | Mle3dModelMediaref.so, Mle3dModelMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-runtime/Mle3dModelMediaref/.libs | **Build the Mle3dModelMediaref library** |
| | Mle3dTextureMapMediaref.so, Mle3dTextureMapMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-runtime/Mle3dTextureMapMediaref/.libs | **Build the Mle3dTextureMapMediaref library** |
| _**mediarefs_runtime_clean**_ | | | **Clean the mediaref artifacts from the build** |
| _**mediarefs_runtime_install**_ | Mle2dImageMediaref.so, Mle2dImageMediaref.a | $MLE_ROOT/lib/rehearsal | **Install the Mle2dImageMediaref library into $MLE_ROOT** |
| | Mle3dColorMapMediaRef.so, Mle3dColorMapMeiaRef.a | $MLE_ROOT/lib/runtime | **Install the Mle3dColorMapMediaref library into $MLE_ROOT** |
| | Mle3dModel.so, Mle3dModel.a | $MLE_ROOT/lib/runtime | **Install the Mle3dModel library into $MLE_ROOT** |
| | Mle3dTextureMapMediaRef.so, Mle3dTextureMapMeiaRef.a | $MLE_ROOT/lib/runtime | **Install the Mle3dTextureMapMediaref library into $MLE_ROOT** |
| _**mediarefs_runtime_uninstall**_ | | | **Uninstall the mediaref libraries from $MLE_ROOT** |

## Mediaref inventor Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**mediarefs_inventor**_ | Mle2dImageMediaref.so, Mle2dImageMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-inventor/Mle2dImageMediaref/.libs | **Build the Mle2dImageMediaref library** |
| | Mle3dColorMapMediaref.so, Mle3dColorMapMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-inventor/Mle3dColorMapMediaref/.libs | **Build the Mle3dColorMapMediaref library** |
| | Mle3dModelMediaref.so, Mle3dModelMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-inventor/Mle3dModelMediaref/.libs | **Build the Mle3dModelMediaref library** |
| | Mle3dTextureMapMediaref.so, Mle3dTextureMapMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-inventor/Mle3dTextureMapMediaref/.libs | **Build the Mle3dTextureMapMediaref library** |
| _**mediarefs_inventor_clean**_ | | | **Clean the mediaref artifacts from the build** |
| _**mediarefs_inventor_install**_ | Mle2dImageMediaref.so, Mle2dImageMediaref.a | $MLE_ROOT/lib/inventor | **Install the Mle2dImageMediaref library into $MLE_ROOT** |
| | Mle3dColorMapMediaRef.so, Mle3dColorMapMeiaRef.a | $MLE_ROOT/lib/inventor | **Install the Mle3dColorMapMediaref library into $MLE_ROOT** |
| | Mle3dModel.so, Mle3dModel.a | $MLE_ROOT/lib/inventor | **Install the Mle3dModel library into $MLE_ROOT** |
| | Mle3dTextureMapMediaRef.so, Mle3dTextureMapMeiaRef.a | $MLE_ROOT/lib/inventor | **Install the Mle3dTextureMapMediaref library into $MLE_ROOT** |
| _**mediarefs_inventor_uninstall**_ | | | **Uninstall the mediaref libraries from $MLE_ROOT** |

* * *

# Set Targets

Currently there is a single Makefile target for building the Magic Lantern sets for multiple Magic Lantern mastering targets: _rehearsal_, _inventor_, and _runtime_.

## Set rehearsal Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**sets_rehearsal**_ | Mle2dSet.so, Mle2dSet.a | $MLE_HOME/Parts/sets/inventor/build/ivset-rehearsal/Iv2dSet/.libs | **Build the Mle2dSet library** |
| | Mle3dSet.so, Mle3dSet.a | $MLE_HOME/Parts/sets/inventor/build/ivset-rehearsal/Iv3dSet/.libs | **Build the Mle3dSet library** |
| _**sets_rehearsal_clean**_ | | | **Clean the set artifacts from the build** |
| _**sets_rehearsal_install**_ | Mle2dSet.so, Mle2dSet.a | $MLE_ROOT/lib/rehearsal | **Install the Mle2dSet library into $MLE_ROOT** |
| | Mle3dSet.so, Mle3dSet.a | $MLE_ROOT/lib/rehearsal | **Install the Mle3dSet library into $MLE_ROOT** |
| _**sets_rehearsal_uninstall**_ | | | **Uninstall the set libraries from $MLE_ROOT** |

## Set runtime Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**sets_runtime**_ | Mle2dSet.so, Mle2dSet.a | $MLE_HOME/Parts/sets/inventor/build/ivset-runtime/Iv2dSet/.libs | **Build the Mle2dSet library** |
| | Mle3dSet.so, Mle3dSet.a | $MLE_HOME/Parts/sets/inventor/build/ivset-runtime/Iv3dSet/.libs | **Build the Mle3dSet library** |
| _**sets_runtime_clean**_ | | | **Clean the set artifacts from the build** |
| _**sets_runtime_install**_ | Mle2dSet.so, Mle2dSet.a | $MLE_ROOT/lib/runtime | **Install the Mle2dSet library into $MLE_ROOT** |
| | Mle3dSet.so, Mle3dSet.a | $MLE_ROOT/lib/runtime | **Install the Mle3dSet library into $MLE_ROOT** |
| _**sets_runtime_uninstall**_ | | | **Uninstall the set libraries from $MLE_ROOT** |

## Set inventor Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**sets_inventor**_ | Mle2dSet.so, Mle2dSet.a | $MLE_HOME/Parts/sets/inventor/build/ivset-inventor/Iv2dSet/.libs | **Build the Mle2dSet library** |
| | Mle3dSet.so, Mle3dSet.a | $MLE_HOME/Parts/sets/inventor/build/ivset-inventor/Iv3dSet/.libs | **Build the Mle3dSet library** |
| _**sets_inventor_clean**_ | | | **Clean the set artifacts from the build** |
| _**sets_inventor_install**_ | Mle2dSet.so, Mle2dSet.a | $MLE_ROOT/lib/inventor | **Install the Mle2dSet library into $MLE_ROOT** |
| | Mle3dSet.so, Mle3dSet.a | $MLE_ROOT/lib/inventor | **Install the Mle3dSet library into $MLE_ROOT** |
| _**sets_inventor_uninstall**_ | | | **Uninstall the set libraries from $MLE_ROOT** |

* * *

# Stage Targets

Currently there is a single Makefile target for building the Magic Lantern stages for multiple Magic Lantern mastering targets: _rehearsal_, _inventor_, and _runtime_.

## Stage rehearsal Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**stages_rehearsal**_ | MleIvStage.so, MleIvStage.a | $MLE_HOME/Parts/stages/inventor/build/linux/ivstage-rehearsal/IvStage/.libs | **Build the MleIvStage library** |
| _**stages_rehearsal_clean**_ | | | **Clean the stage artifacts from the build** |
| _**stages_rehearsal_install**_ | MleIvStage.so, MleIvStage.a | $MLE_ROOT/lib/rehearsal | **Install the MleIvStage library into $MLE_ROOT** |
| _**stages_rehearsal_uninstall**_ | | | **Uninstall the stage libraries from $MLE_ROOT** |

## Stage runtime Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**stages_runtime**_ | MleIvStage.so, MleIvStage.a | $MLE_HOME/Parts/stages/inventor/build/linux/ivstage-runtime/IvStage/.libs | **Build the MleIvStage library** |
| _**stages_runtime_clean**_ | | | **Clean the stage artifacts from the build** |
| _**stages_runtime_install**_ | MleIvStage.so, MleIvStage.a | $MLE_ROOT/lib/rehearsal | **Install the MleIvStage library into $MLE_ROOT** |
| _**stages_runtime_uninstall**_ | | | **Uninstall the stage libraries from $MLE_ROOT** |

## Stage inventor Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**stages_inventor**_ | MleIvStage.so, MleIvStage.a | $MLE_HOME/Parts/stages/inventor/build/linux/ivstage-inventor/IvStage/.libs | **Build the MleIvStage library** |
| _**stages_inventor_clean**_ | | | **Clean the stage artifacts from the build** |
| _**stages_inventor_install**_ | MleIvStage.so, MleIvStage.a | $MLE_ROOT/lib/inventor | **Install the MleIvStage library into $MLE_ROOT** |
| _**stages_inventor_uninstall**_ | | | **Uninstall the stage libraries from $MLE_ROOT** |

* * *

# Actor Targets

Currently there is a single Makefile target for building the Magic Lantern actors for multiple Magic Lantern mastering targets: _rehearsal_, _inventor_, and _runtime_.

## Actor rehearsal Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**actors_rehearsal**_ | Mle2dImageActor.so, Mle2dImageActor.a | $MLE_HOME/Parts/actors/inventor/build/linux/ivactor-rehearsal/Mle2dImageActor/.libs | **Build the Mle2dImageActor library** |
| | Mle3dCameraActor.so, Mle3dCameraActor.a | $MLE_HOME/Parts/actors/inventor/build/linux/ivactor-rehearsal/Mle3dCameraActor/.libs | **Build the Mle3dCameraActor library** |
| | MleEscapeActor.so, MleEscapeActor.a | $MLE_HOME/Parts/actors/inventor/build/linux/ivactor-rehearsal/MleEscapeActor/.libs | **Build the MleEscapeActor library** |
| _**actors_rehearsal_clean**_ | | | **Clean the actor artifacts from the build** |
| _**actors_rehearsal_install**_ | Mle2dImageActor.so, Mle2dImageActor.a | $MLE_ROOT/lib/rehearsal | **Install the Mle2dImageActor library into $MLE_ROOT** |
| | Mle3dCameraActor.so, Mle3dCameraActor.a | $MLE_ROOT/lib/rehearsal | **Install the Mle3dCameraActor library into $MLE_ROOT** |
| | MleEscapeActor.so, MleEscapeActor.a | $MLE_ROOT/lib/rehearsal | **Install the MleEscapeActor library into $MLE_ROOT** |
| _**actors_rehearsal_uninstall**_ | | | **Uninstall the actor libraries from $MLE_ROOT** |

## Actor runtime Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**actors_runtime**_ | Mle2dImageActor.so, Mle2dImageActor.a | $MLE_HOME/Parts/actors/inventor/build/linux/ivactor-runtime/Mle2dImageActor/.libs | **Build the Mle2dImageActor library** |
| | Mle3dCameraActor.so, Mle3dCameraActor.a | $MLE_HOME/Parts/actors/inventor/build/linux/ivactor-runtime/Mle3dCameraActor/.libs | **Build the Mle3dCameraActor library** |
| | MleEscapeActor.so, MleEscapeActor.a | $MLE_HOME/Parts/actors/inventor/build/linux/ivactor-runtime/MleEscapeActor/.libs | **Build the MleEscapeActor library** |
| _**actors_runtime_clean**_ | | | **Clean the actor artifacts from the build** |
| _**actors_runtime_install**_ | Mle2dImageActor.so, Mle2dImageActor.a | $MLE_ROOT/lib/runtime | **Install the Mle2dImageActor library into $MLE_ROOT** |
| | Mle3dCameraActor.so, Mle3dCameraActor.a | $MLE_ROOT/lib/runtime| **Install the Mle3dCameraActor library into $MLE_ROOT** |
| | MleEscapeActor.so, MleEscapeActor.a | $MLE_ROOT/lib/runtime | **Install the MleEscapeActor library into $MLE_ROOT** |
| _**actors_runtime_uninstall**_ | | | **Uninstall the actor libraries from $MLE_ROOT** |

## Actor inventor Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**actors_inventor**_ | Mle2dImageActor.so, Mle2dImageActor.a | $MLE_HOME/Parts/actors/inventor/build/linux/ivactor-inventor/Mle2dImageActor/.libs | **Build the Mle2dImageActor library** |
| | Mle3dCameraActor.so, Mle3dCameraActor.a | $MLE_HOME/Parts/actors/inventor/build/linux/ivactor-inventor/Mle3dCameraActor/.libs | **Build the Mle3dCameraActor library** |
| | MleEscapeActor.so, MleEscapeActor.a | $MLE_HOME/Parts/actors/inventor/build/linux/ivactor-inventor/MleEscapeActor/.libs | **Build the MleEscapeActor library** |
| _**actors_inventor_clean**_ | | | **Clean the actor artifacts from the build** |
| _**actors_inventor_install**_ | Mle2dImageActor.so, Mle2dImageActor.a | $MLE_ROOT/lib/inventor | **Install the Mle2dImageActor library into $MLE_ROOT** |
| | Mle3dCameraActor.so, Mle3dCameraActor.a | $MLE_ROOT/lib/inventor| **Install the Mle3dCameraActor library into $MLE_ROOT** |
| | MleEscapeActor.so, MleEscapeActor.a | $MLE_ROOT/lib/inventor | **Install the MleEscapeActor library into $MLE_ROOT** |
| _**actors_inventor_uninstall**_ | | | **Uninstall the actor libraries from $MLE_ROOT** |