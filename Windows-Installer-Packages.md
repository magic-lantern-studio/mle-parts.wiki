Six installer projects are available for generating MSI packages for the Windows platform.

* **mediaref_wix_package**: WIX project used to build Media Reference MSI packages for Release and Debug library artifacts
* **ivrole_wix_package**: WIX project used to build Inventor Role MSI packages for Release and Debug library artifacts (support library)
* **role_wix_package**: WIX project used to build Inventor Role MSI packages for Release and Debug library artifacts (actual roles)
* **set_wix_package**: WIX project used to build Inventor Set MSI packages for Release and Debug library artifacts
* **stage_wix_package**: WIX project used to build Rehearsal Stage MSI packages for Release and Debug library artifacts
* **actor_wix_package**: WIX project used to build Actor MSI packages for Release and Debug library artifacts

## Table of Contents

  * [WIX Project for MSI Packages](#wix-project-for-msi-packages)
    * [Build mediareaf Release Package](#build-mediaref-release-package)
    * [Build mediareaf Debug Package](#build-mediaref-debug-package)
    * [Build ivrole Release Package](#build-ivrole-release-package)
    * [Build ivrole  Debug Package](#build-ivrole-debug-package)
    * [Build role Release Package](#build-role-release-package)
    * [Build role Debug Package](#build-role-debug-package)
    * [Build set Release Package](#build-set-release-package)
    * [Build set Debug Package](#build-set-debug-package)
    * [Build stage Release Package](#build-stage-release-package)
    * [Build stage Debug Package](#build-stage-debug-package)
    * [Build actor Release Package](#build-actor-release-package)
    * [Build actor Debug Package](#build-actor-debug-package)

# WIX Project for MSI Packages

This is the preferred way to build the MSI packages for the Magic Lantern Parts libraries.

***

## Build mediaref Release Package

Select the **Release** configuration in Visual Studio 2022 MleMediaRefs Solution. Build the package by right-clicking on the _mediaref_wix_package_ Visual Studio 2022 project and selecting **Build**. The Media Reference Release libraries will be built and the artifacts will be placed into the MSI package.

The Release **mediaref_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\mediaref\rehearsal\build\msvc17\mediaref_wix_package\bin\x64\Release\en-US_ directory.

### Install meidaref Release Package

TBD

## Build mediaref Debug Package

Select the **Debug** configuration in Visual Studio 2022 MleMediaRefs Solution. Build the package by right-clicking on the _mediaref_wix_package_ Visual Studio 2022 project and selecting **Build**. The Media Reference Debug libraries will be built and the artifacts will be placed into the MSI package.

The Debug **mediaref_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\mediaref\rehearsal\build\msvc17\mediaref_wix_package\bin\x64\Debug\en-US_ directory.

### Install mediaref Debug Package

TBD

***

## Build ivrole Release Package

Select the **Release** configuration in Visual Studio 2022 MleRoles Solution. Build the package by right-clicking on the _ivrole_wix_package_ Visual Studio 2022 project and selecting **Build**. The ivrole Release libraries will be built and the artifacts will be placed into the MSI package.

The Release **ivrole_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\roles\inventor\build\msvc17\ivrole_wix_package\bin\x64\Release\en-US_ directory.

### Install ivrole Release Package

TBD

## Build ivrole Debug Package

Select the **Debug** configuration in Visual Studio 2022 MleRoles Solution. Build the package by right-clicking on the _ivrole_wix_package_ Visual Studio 2022 project and selecting **Build**. The ivrole Debug libraries will be built and the artifacts will be placed into the MSI package.

The Debug **ivrole_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\roles\inventor\build\msvc17\ivrole_wix_package\bin\x64\Debug\en-US_ directory.

### Install ivrole Debug Package

TBD

***

## Build role Release Package

Select the **Release** configuration in Visual Studio 2022 MleRoles Solution. Build the package by right-clicking on the _role_wix_package_ Visual Studio 2022 project and selecting **Build**. The role Release libraries will be built and the artifacts will be placed into the MSI package.

The Release **role_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\roles\win32\build\msvc17\role_wix_package\bin\x64\Release\en-US_ directory.

### Install role Release Package

TBD

## Build role Debug Package

Select the **Debug** configuration in Visual Studio 2022 MleRoles Solution. Build the package by right-clicking on the _role_wix_package_ Visual Studio 2022 project and selecting **Build**. The role Debug libraries will be built and the artifacts will be placed into the MSI package.

The Debug **role_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\roles\win32\build\msvc17\role_wix_package\bin\x64\Debug\en-US_ directory.

### Install role Debug Package

TBD

***

## Build set Release Package

Select the **Release** configuration in Visual Studio 2022 MleSets Solution. Build the package by right-clicking on the _set_wix_package_ Visual Studio 2022 project and selecting **Build**. The set Release libraries will be built and the artifacts will be placed into the MSI package.

The Release **set_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\sets\win32\build\msvc17\set_wix_package\bin\x64\Release\en-US_ directory.

### Install set Release Package

TBD

## Build set Debug Package

Select the **Debug** configuration in Visual Studio 2022 MleSets Solution. Build the package by right-clicking on the _set_wix_package_ Visual Studio 2022 project and selecting **Build**. The set Debug libraries will be built and the artifacts will be placed into the MSI package.

The Debug **set_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\sets\win32\build\msvc17\set_wix_package\bin\x64\Debug\en-US_ directory.

### Install set Debug Package

TBD

***

## Build stage Release Package

Select the **Release** configuration in Visual Studio 2022 MleStages Solution. Build the package by right-clicking on the _stage_wix_package_ Visual Studio 2022 project and selecting **Build**. The stage Release libraries will be built and the artifacts will be placed into the MSI package.

The Release **stage_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\stages\rehearsal\build\msvc17\stage_wix_package\bin\x64\Release\en-US_ directory.

### Install stage Release Package

TBD

## Build stage Debug Package

Select the **Debug** configuration in Visual Studio 2022 MleStages Solution. Build the package by right-clicking on the _stage_wix_package_ Visual Studio 2022 project and selecting **Build**. The stage Debug libraries will be built and the artifacts will be placed into the MSI package.

The Debug **stage_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\stages\rehearsal\build\msvc17\stage_wix_package\bin\x64\Debug\en-US_ directory.

### Install stage Debug Package

TBD

***

## Build actor Release Package

Select the **Release** configuration in Visual Studio 2022 MleActors Solution. Build the package by right-clicking on the _actor_wix_package_ Visual Studio 2022 project and selecting **Build**. The actor Release libraries will be built and the artifacts will be placed into the MSI package.

The Release **actor_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\actors\rehearsal\build\msvc17\actor_wix_package\bin\x64\Release\en-US_ directory.

### Install actor Release Package

TBD

## Build actor Debug Package

Select the **Debug** configuration in Visual Studio 2022 MleActors Solution. Build the package by right-clicking on the _actor_wix_package_ Visual Studio 2022 project and selecting **Build**. The actor Debug libraries will be built and the artifacts will be placed into the MSI package.

The Debug **actor_wix_package.msi** file will be found in the _%MLE_HOME%\Parts\actors\rehearsal\build\msvc17\actor_wix_package\bin\x64\Debug\en-US_ directory.

### Install actor Debug Package

TBD