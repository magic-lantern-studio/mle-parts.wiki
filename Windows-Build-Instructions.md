The Magic Lantern Digital Parts Libraries may be built using Visual Studio 2022.

These instructions build the parts libraries for the Magic Lantern Studio SDK and tools.

## Table of Contents

* [Dependencies](#dependencies)
* [Visual Studio Build Instructions](#visual-studio-build-instructions)
  * [Build the Magic Lantern SDK MediaRefs](#build-the-magic-lantern-sdk-mediaRefs)
  * [Build the Magic Lantern SDK Roles](#build-the-magic-lantern-sdk-roles)
  * [Build the Magic Lantern SDK Sets](#build-the-magic-lantern-sdk-sets)
  * [Build the Magic Lantern SDK Behavior Packages](#build-the-magic-lantern-sdk-behavior-packages)
  * [Build the Magic Lantern SDK Actors](#build-the-magic-lantern-sdk-actors)
  * [Build the Magic Lantern Authoring Toolkit](#build-the-magic-lantern-authoring-toolkit)
  * [Build the Magic Lantern SDK Stages](#build-the-magic-lantern-sdk-stages)

# Dependencies

The following dependencies are required to build these libraries:

[Environment Variables](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-using-Microsoft-Visual-Studio#environment-variables)

# Visual Studio Build Instructions

These instructions build the Magic Lantern parts libraries for the Windows platform. Parts include Actors, Roles, Media References, Sets and Stages.

## **Build the Magic Lantern SDK MediaRefs**

These instructions build the Magic Lantern Media References for the Inventor (Rehearsal) platform. 

  * Visual Studio 2022Solution: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc17\MleMediaRefs.sln"_
  * Visual Studio 2022Solution: _"$MLE_HOME\Parts\mediaref\brender\build\msvc17\MleMediaRefs.sln"_ (**Deprecated**)
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc15\MleMediaRefs.sln"_ (**Obsolete**)
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\mediaref\brender\build\msvc15\MleMediaRefs.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\mediaref\brender\build\msvc10\MleMediaRefs.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc10\MleMediaRefs.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\mediaref\brender\build\msvc8\MleMediaRefs.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc8\MleMediaRefs.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\mediaref\brender\build\msvc6\MleMediaRefs.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc6\MleMediaRefs.dsw"_ (**Obsolete**) 

  
The library components that are built for the BRender platform include

>[!Note]
> The _BRender_ platform has been deprecated.

Library | Directory Location | Component 
------- | ------------------ | ---------
_**brmrefs.lib**_ | _"$MLE_ROOT\lib64\brender"_ | Magic Lantern Studio SDK (BRender Release - **Deprecated**) 
_**brmrefsd.lib**_ | _"$MLE_ROOT\lib64\brender"_ | Magic Lantern Studio SDK (BRender Debug - **Deprecated**) 

  
The media references that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**Mle2dImageMediaRef.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | 2D Image MediaRef (Release DLL)
_**Mle2dImageMediaRef.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | 2D Image MediaRef (Release DLL Symbols)
_**Mle2dImageMediaRefd.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | 2D Image MediaRef (Debug DLL)
_**Mle2dImageMediaRefd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | 2D Image MediaRef (Debug DLL Symbols)
_**Mle3dColorMapMediaRef.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | 3D Color Map MediaRef (Release DLL)
_**Mle3dColorMapMediaRef.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | 3D Color Map MediaRef (Release DLL Symbols)
_**Mle3dColorMapMediaRefd.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | 3D Color Map MediaRef (Debug DLL)
_**Mle3dColorMapMediaRefd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | 3D Color Map MediaRef (Debug DLL Symbols)
_**Mle3dModelMediaRef.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | 3D Model MediaRef (Release DLL)
_**Mle3dModelMediaRef.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | 3D Model MediaRef (Release DLL Symbols)
_**Mle3dModelMediaRefd.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | 3D Model MediaRef (Debug DLL)
_**Mle3dModelMediaRefd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | 3D Model MediaRef (Debug DLL Symbols)
_**Mle3dTextureMapMediaRef.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | 3D Texture Map MediaRef (Release DLL)
_**Mle3dTextureMapMediaRef.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | 3D Texture Map MediaRef (Release DLL Symbols)
_**Mle3dTextureMapMediaRefd.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | 3D Texture Map MediaRef (Debug DLL)
_**Mle3dTextureMapMediaRefd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | 3D Texture Map MediaRef (Debug DLL Symbols)

* * *

## **Build the Magic Lantern SDK Roles**

These instructions build the Magic Lantern Roles for the Inventor (Rehearsal) platforms. 

>[!Note]
> The BRender platform has been deprecated.

  * Visual Studio 2022 Solution: _"$MLE_ROOT\Parts\roles\inventor\build\msvc17\MleRoles.sln"_
  * Visual Studio 2022 Solution: _"$MLE_ROOT\Parts\roles\win32\build\msvc17\MleRoles.sln"_
  * Visual Studio 2022 Solution: _"$MLE_ROOT\Parts\roles\brender\build\msvc17\brender.sln"_ (**Deprecated**)
  * Visual Studio 2017 Solution: _"$MLE_ROOT\Parts\roles\inventor\build\msvc15\MleRoles.sln"_ (**Obsolete**)
  * Visual Studio 2017 Solution: _"$MLE_ROOT\Parts\roles\win32\build\msvc15\MleRoles.sln"_ (**Obsolete**)
  * Visual Studio 2017 Solution: _"$MLE_ROOT\Parts\roles\brender\build\msvc15\brender.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_ROOT\Parts\roles\brender\build\msvc10\brender.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_ROOT\Parts\roles\inventor\build\msvc10\inventor.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_ROOT\Parts\roles\win32\build\msvc10\MleRoles.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_ROOT\Parts\roles\brender\build\msvc8\brender.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_ROOT\Parts\roles\inventor\build\msvc8\inventor.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_ROOT\Parts\roles\win32\build\msvc8\MleRoles.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_ROOT\Parts\roles\brender\build\msvc6\brender.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_ROOT\Parts\roles\inventor\build\msvc6\inventor.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_ROOT\Parts\roles\win32\build\msvc6\MleRoles.dsw"_ (**Obsolete**) 

  
The library components that are built for the BRender platform include 

>[!Note]
> The _BRender_ platform has been deprecated.

Library | Directory Location | Component 
------- | ------------------ | ---------
_**brroles.lib**_ | _"$MLE_ROOT\lib64\brender"_ | Magic Lantern Studio SDK (BRender Release - **Deprecated**) 
_**brrolesd.lib**_ | _"$MLE_ROOT\lib64\brender"_ | Magic Lantern Studio SDK (BRender Debug - **Deprecated**) 

  
The roles that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**ivroles.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Studio SDK(Inventor Release) 
_**ivrolesd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Studio SDK (Inventor Debug) 
_**Mle2dRole.dll**_  | _"$MLE_ROOT\bin64\rehearsal"_ | Role for 2-dimensional rendering (Release DLL) 
_**Mle2dRole.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Role for 2-dimensional rendering (Release DLL Symbols) 
_**Mle2dRoled.dll**_  | _"$MLE_ROOT\bin64\rehearsal"_ | Role for 2-dimensional rendering (Debug DLL)
_**Mle2dRoled.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Role for 2-dimensional rendering (Debug DLL Symbols)
_**Mle2dImageRole.dll**_  | _"$MLE_ROOT\bin64\rehearsal"_  | Role for 2-dimensional image (Release DLL)
_**Mle2dImageRole.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Role for 2-dimensional image (Release DLL Symbols) 
_**Mle2dImageRoled.dll**_  | _"$MLE_ROOT\bin64\rehearsal"_ | Role for 2-dimensional image(Debug DLL)
_**Mle2dImageRoled.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Role for 2-dimensional image(Debug DLL Symbols)
_**Mle3dRole.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ |Role for 3-dimensional rendering (Release DLL)
_**Mle3dRole.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Role for 3-dimensional rendering (Release DLL Symbols) 
_**Mle3dRoled.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Role for 3-dimensional rendering (Debug DLL)
_**Mle3dRoled.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Role for 3-dimensional rendering (Debug DLL Symbols)

* * *

## **Build the Magic Lantern SDK Sets**

These instructions build the Magic Lantern Sets for the Inventor (Rehearsal) platform. 

>[!Note]
> The _BRender_ platform has been deprecated.

  * Visual Studio 2022 Solution: _"$MLE_ROOT\Parts\sets\win32\build\msvc17\MleSets.sln"_
  * Visual Studio 2022 Solution: _"$MLE_ROOT\Parts\sets\brender\build\msvc17\MleSets.sln"_ (**Deprecated**)
  * Visual Studio 2017 Solution: _"$MLE_ROOT\Parts\sets\win32\build\msvc15\MleSets.sln"_ (**Obsolete**)
  * Visual Studio 2017 Solution: _"$MLE_ROOT\Parts\sets\brender\build\msvc15\MleSets.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_ROOT\Parts\sets\brender\build\msvc10\MleSets.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_ROOT\Parts\sets\win32\build\msvc10\MleSets.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_ROOT\Parts\sets\brender\build\msvc8\MleSets.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_ROOT\Parts\sets\win32\build\msvc8\MleSets.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_ROOT\Parts\sets\brender\build\msvc6\MleSets.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_ROOT\Parts\sets\win32\build\msvc6\MleSets.dsw"_ (**Obsolete**) 

  
The library components that are built for the BRender platform include 

>[!Note]
> The _BRender_ platform has been deprecated.

Library | Directory Location | Component 
------- | ------------------ | ---------
_**brsets.lib**_ | _"$MLE_ROOT\lib64\brender"_ | Magic Lantern Studio SDK (BRender Release - **Deprecated**) 
_**brsetsd.lib**_ | _"$MLE_ROOT\lib64\brender"_ | Magic Lantern Studio SDK (BRender Debug - **Deprecated**) 

  
The sets that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**Mle2dSet.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Set for 2-dimensional rendering (Release Dll)
_**Mle2dSet.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Set for 2-dimensional rendering (Release DLL Symbols) 
_**Mle2dSetd.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Set for 2-dimensional rendering (Debug DLL) 
_**Mle2dSetd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Set for 2-dimensional rendering (Debug DLL Symbols) 
_**Mle3dSet.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Set for 3-dimensional rendering (Release DLL)
_**Mle3dSet.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Set for 3-dimensional rendering (Release DLL Symbols)
_**Mle3dSetd.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Set for 3-dimensional rendering (Debug DLL) 
_**Mle3dSetd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Set for 3-dimensional rendering (Debug DLL Symbols) 

* * *

## **Build the Magic Lantern SDK Behavior Packages**

These instructions build the Magic Lantern Behavior Packages for the Windows platform. 

>[!Note]
> The _BRender_ platform has been deprecated.

  * Visual Studio 2022 Solution: _"$MLE_HOME\Parts\packages\win32\build\msvc17\MlePackages.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\packages\win32\build\msvc15\MlePackages.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\packages\win32\build\msvc10\MlePackages.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\packages\win32\build\msvc8\MlePackages.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\packages\win32\build\msvc6\MlePackages.dsw"_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**pkgs.lib**_ | _"$MLE_ROOT\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK (Floating-point Release) 
_**pkgsd.lib**_ | _"$MLE_ROOT\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK (Floating-point Debug) 
_**fpkgs.lib**_ | _"$MLE_ROOT\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK(Fixed-point Release) 
_**fpkgsd.lib**_ | _"$MLE_ROOT\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK (Fixed-point Debug) 

* * *

## **Build the Magic Lantern SDK Actors**

These instructions build the Magic Lantern Actors for the Inventor platform. 

>[!Note]
> The _BRender_ platform has been deprecated.

  * Visual Studio 2022 Solution: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc17\MleActors.sln"_
  * Visual Studio 2022 Solution: _"$MLE_HOME\Parts\actors\brender\build\msvc17\MleActors.sln"_ (**Deprecated**)
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc15\MleActors.sln"_ (**Obsolete**)
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\actors\brender\build\msvc15\MleActors.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\actors\brender\build\msvc10\MleActors.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc10\MleActors.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\actors\brender\build\msvc8\MleActors.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc8\MleActors.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\actors\brender\build\msvc6\MleActors.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc6\MleActors.dsw"_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**actors.lib**_ | _"$MLE_ROOT\lib64\runtime\stdcall"_ | Magic Lantern Studio SDK (Release) 
_**actors.lib**_ | _"$MLE_ROOT\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK (Release) 
_**actorsd.lib**_ | _"$MLE_ROOT\lib64\runtime\stdcall"_ | Magic Lantern Studio SDK (Debug)
_**actorsd.lib**_  | _"$MLE_ROOT\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK (Debug)
  
The actors that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleEscapeActor.dll**_  | _"$MLE_ROOT\bin64\rehearsal"_ | Escape Key Actor (Release DLL)
_**MleEscapeActor.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Escape Key Actor (Release DLL Symbols)
_**MleEscapeActord.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_  | Escape Key Actor (Debug DLL) 
_**MleEscapeActord.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Escape Key Actor (Debug DLL Symbols) 
_**Mle3dCameraActor.dl**l_ | _"$MLE_ROOT\bin64\rehearsal"_ | 3D Camera Actor (Release DLL)
_**Mle3dCameraActor.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ |3D Camera Actor (Release DLL Symbols)
_**Mle3dCameraActord.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | 3D Camera Actor (Debug DLL)
_**Mle3dCameraActord.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | 3D Camera Actor (Debug DLL Symbols) 
_**Mle2dImageActor.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Image Actor (Release DLL)
_**Mle2dImageActor.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Image Actor (Release DLL Symbols)
_**Mle2dImageActord.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Image Actor (Debug DLL)
_**Mle2dImageActord.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Image Actor (Debug DLL Symbols)

* * *

## **Build the Magic Lantern Authoring Toolkit**

These instructions build the Magic Lantern Studio Authoring Toolkit, ATK, for the Inventor platform. 

  * Visual Studio 2022 Solution: _"$MLE_HOME\ATK\win32\build\msvc15\ATK.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\ATK\win32\build\msvc15\ATK.sln"_ (**Obsolete**
  * Visual Studio 2010 Solution: _"$MLE_HOME\ATK\win32\build\msvc10\ATK.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\ATK\win32\build\msvc8\ATK.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\ATK\win32\build\msvc6\ATK.dsw"_ (**Obsolete**) 
 
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mleatk.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Studio ATK (Release) 
_**mleatkd.lib**_ |  _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Studio ATK (Debug) 

* * *

## **Build the Magic Lantern SDK Stages**

These instructions build the Magic Lantern Stages for the Inventor platform. 

  * Visual Studio 2022 Solution: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc17\MleStages.sln"_
  * Visual Studio 2022 Solution: _"$MLE_HOME\Parts\stages\brender\build\msvc17\MleStages.sln"_ (**Deprecated**)
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc15\MleStages.sln"_ (**Obsolete**)
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\stages\brender\build\msvc15\MleStages.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\stages\brender\build\msvc10\MleStages.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc10\MleStages.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\stages\brender\build\msvc8\MleStages.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc8\MleStages.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\stages\brender\build\msvc6\MleStages.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc6\MleStages.dsw"_ (**Obsoslete**) 
  
The library components that are built for the BRender platform include

>[!Note]
> The _BRender_ platform has been deprecated.

Library | Directory Location | Component 
------- | ------------------ | ---------
_**pcstage.lib**_ | _"$MLE_ROOT\lib64\brender"_ | A common stage library for the Win32 platform (BRender Release - **Deprecated**) 
_**pcstaged.lib**_ | _"$MLE_ROOT\lib64\brender"_ | A common stage library for the Win32 platform (BRender Debug - **Deprecated**) 
_**brstage.lib**_ | _"$MLE_ROOT\lib64\brender"_ | Magic Lantern Studio SDK (BRender Release - **Deprecated**) 
_**brstaged.lib**_ | _"$MLE_ROOT\lib64\brender"_ |Magic Lantern Studio SDK (Brender Debug - **Deprecated**) 

  
The stages that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleIvStage.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_  | Inventor Stage (Release DLL)
_**MleIvStage.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Inventor Stage (Release DLL Symbols)
_**MleIvStaged.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Inventor Stage (Debug DLL)
_**MleIvStaged.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Inventor Stage (Debug DLL Symbols)

* * *