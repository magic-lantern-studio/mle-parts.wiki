Six installer projects are available for generating MSI packages for the Windows platform.

**mediaref_wix_package**: WIX project used to build Media Reference MSI packages for Release and Debug library artifacts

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