The Magic Lantern Digital Parts Libraries may be built using Visual Studio 2022.

These instructions build the parts libraries for the Magic Lantern Studio SDK and tools.

## Table of Contents

* [Dependencies](#dependencies)
* [Visual Studio Build Instructions](#visual-studio-build-instructions)
  * [Build the Magic Lantern SDK MediaRefs](#build-the-magic-lantern-sdk-mediaRefs)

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