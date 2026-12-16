# Changelog

## VERSION

* Revert manifest to v14 version `14.52.37025.0` due to Microsoft rollback of VcRedist installer version [#258](https://github.com/EUCPilots/vcredist/issues/258)

## 5.0.10

* Uses a remote VcRedist manifest by default [VisualCRedistributables.json](https://raw.githubusercontent.com/EUCPilots/vcredist/refs/heads/main/VcRedist/VisualCRedistributables.json) to enable the manifest to be updated without having to update the module
* Update public and private functions for robustness and hardening

### Breaking changes

* Minimum PowerShell version is now 5.1; TLS 1.2 is enforced for web requests
* The manifest is now a flat schema: `{ SchemaVersion, Updated, Entries[] }`, each entry has a `Supported` boolean
* `Get-VcList -Export` filters by `Supported`, `Unsupported` or `All`; the default is `Supported`
* `Save-VcRedist` and `Install-VcRedist` require installers to be downloaded over HTTPS from an allowed Microsoft host and to carry a valid Microsoft Authenticode signature
* Removes the `-Path` parameter from `Get-VcList` and `Export-VcManifest`; the manifest source can't be overridden
* Removes the exported `$VcManifest` variable

### New and improved

* The manifest is read from the repository and falls back to the bundled manifest on any failure; use `-Source Auto|Remote|Bundled`. The bundled manifest is used if the remote one is older
* Adds manifest-defined install ordering, validates manifest release coverage, and preserves install order when exporting
* Installs redistributables in the declared order, validates releases before starting installers, and supports forcing x64 installation on ARM64
* Adds architecture-aware manifest validation and filtering, including native AMD64 and ARM64 handling across deployment integrations
* Hardens web requests with HTTPS and redirect validation, proxy handling, and improved TLS behavior
* Improves process execution with argument quoting, timeouts, output limits, and exit-code handling
* Validates installer paths and improves installed-software discovery and download destination handling
* Improves Intune, ConfigMgr, and MDT imports with architecture-aware requirements, detection rules, `-WhatIf` support, and error handling
* Updates CI test selection and manifest-update workflows; removes Codecov configuration
* Adds translated help documentation and expands test coverage
* `VcRedist.psm1` now verifies that the `Public` and `Private` function directories exist before loading, throws an error if duplicate function file names are found, and sorts function files for consistent loading. Only explicitly declared functions and selected aliases are exported.
* Adds `-Proxy` and `-ProxyCredential` to every function that fetches or downloads content
* `Install-VcRedist` and `Uninstall-VcRedist` check installer exit codes; `Uninstall-VcRedist` expands environment variables in uninstall commands
* `Invoke-Process` fails on unexpected exit codes
* `Import-VcIntuneApplication` and `Export-VcManifest` support `-WhatIf`
* `Import-VcIntuneApplication -ImportAsUpdate` imports a dedicated update package for each VcRedist with an "Update for" prefix in the display name and adds an older-runtime file-version requirement based on each package's detection file (#204)
* Corrects the bundled detection file names for the 2012 and 2013 redistributables
* `Save-VcRedist` creates the `-Path` folder if it does not exist and fails before downloading if it cannot (#219)
* Web requests use a `VcRedist/<version> (...)` user agent instead of the Chrome browser user agent
* Fixes `Import-VcIntuneApplication` requirement rule architecture: `All` is no longer valid, x86 packages now use `x64x86`, and ARM64 packages use `arm64` (#207)
* Fixes `New-VcMdtBundle` and `Update-VcMdtBundle` `-WhatIf` target, and the ConfigMgr location restore in `Import-VcConfigMgrApplication`
* MDT tests now use stubs and mocks; `tests/Install-Mdt.ps1` is removed
* Updates manifest maintenance for ARM64 and adds a manual clean uninstall/download update workflow
* Separates read-only module validation, release PR preparation, and approved Gallery publishing
* Tests release artifacts on Windows PowerShell 5.1 and PowerShell 7, on x64 and ARM64
* Validates release versions, tags, documentation and Gallery package contents; supports safe publication retries
* Fixes module test discovery and custom analyzer keyword detection

### Deprecated

* The MDT functions (`Import-VcMdtApplication`, `New-VcMdtBundle`, `Update-VcMdtApplication`, `Update-VcMdtBundle`) warn that they are deprecated

## 4.1.527

* Update Visual C++ Redistributables to `14.51.36247.0`

## 4.1.526

* Updates 2022 Visual C++ Redistributables to latest v14
* Changes `2022` release property to `14` to reflect latest version
* Updates module icon to new Visual Studio 2026 icon
* Validates `Get-InstalledVcRedist` returns the correct architecture on ARM64

## 4.1.523

* Fixes x64 Redistributable Architecture detection fallback
* Adds ARM64 Redistributable Architecture detection fallback
  
## 4.1.522

* Update VcRedist `2022` to `14.44.35211.0`

## 4.1.517

* Updates `Import-VcIntuneApplication` to add file detection information on imported Intune packages.
* Updates `Import-VcIntuneApplication` to check Intune for a matching Visual C++ Redistributable packages before attempting to import. If a matching package does not exist or requires a version update, `Import-VcIntuneApplication` will then import a Visual C++ Redistributable package
* Adds new function - `Get-VcIntuneApplication` to return the list of Visual C++ Redistributable packages imported by `Import-VcIntuneApplication`
* Adds new function - `Remove-VcIntuneApplication` to remove Visual C++ Redistributable packages imported by `Import-VcIntuneApplication`

## 4.1.505

* Fix ARM64 properties for VcRedist `2022` to `14.44.35208.0`

## 4.1.504

* Updates VcRedist `2022` to `14.44.35208.0`

## 4.1.503

* Updates VcRedist `2022` to `14.44.35112.1`

## 4.1.502

* Update VcRedist `2022` to `14.42.34438.0`

## 4.1.501

* Fixes the product code for VcRedist `2013` x86

## 4.1.500

* Update VcRedist `2022` to `14.42.34433.0`

## 4.1.499

* Update VcRedist `2022` to `14.40.33816.0`
* Update VcRedist `2019` to `14.29.30156.0`
* Update VcRedist `2017` to `14.16.27052.0`

## 4.1.498

* Moves the `2012` and `2013` releases to the Unsupported Redistributables list, see [Microsoft Visual C++ Redistributable latest supported downloads](https://learn.microsoft.com/en-au/cpp/windows/latest-supported-vc-redist?view=msvc-170) for information on supported releases
* Adds the `ARM64` architecture to the `2022` release
* Fixes an issue with the output from internal function `New-MdtDrive`

## 4.1.497

* Update Redistributables `2022` to `14.40.33810.0`

## 4.1.496

* Fix an issue with `Import-VcIntuneApplication` where it would not accept output from `Save-VcRedist` [#149](https://github.com/aaronparker/vcredist/issues/149)

## 4.1.495

* Update Redistributables `2022` to `14.38.33135.0`

## 4.1.494

* Fix an issue where Redistributables imported into MDT do not install #144 
* Fix an issue when importing the Redistributables into an MDT deployment share 
* Update Redistributables `2019` to `14.29.30153.0`
* Update Redistributables `2022` to `14.38.33130.0`

## 4.1.493

* Fixes an issue with `Import-VcConfigMgrApplication` [#142](https://github.com/aaronparker/vcredist/issues/142) [#96](https://github.com/aaronparker/vcredist/issues/96)

## 4.1.482

* Change `MinimumRequiredOperatingSystem` default value to `W10_1809` due to change in Intune expected valued [#132](https://github.com/aaronparker/vcredist/issues/132)

## 4.1.480

* Updates `Install-VcRedist`, `Import-VcConfigMgrApplication`, `Import-VcMdtApplication`, and `Import-VcIntuneApplication` to use the output from `Save-VcRedist`, removing the need for the `-Path` parameter [#123](https://github.com/aaronparker/vcredist/discussions/123)
* Removes the following Redistributables from the manifest as they are no longer available for download from Microsoft [#114](https://github.com/aaronparker/vcredist/issues/114):

    * Visual C++ 2005 SP1 Redistributable Package 8.0.56336
    * Visual C++ 2005 SP1 Redistributable Package 8.0.50727.42
    * Visual C++ 2008 Redistributable Package 9.0.21022
    * Visual C++ 2008 Redistributable Package 9.0.21022.218
    * Visual C++ 2008 Redistributable Package 9.0.30729
    * Visual C++ 2008 Redistributable Package 9.0.21022

## 4.0.461

* Update for VcRedist 2022 version `14.34.31938.0`

## 4.0.460

* This update is primarily a result of code improvements through implementing additional testing and code coverage reports
* Includes general code improvements including simplifying routines and consistent throwing behavior in the event of errors
* Changes the output from `Uninstall-VcRedist` to return status codes for uninstall results
* Updates `Export-VcManifest` to output a `System.IO.FileSystemInfo` object instead of a string
* Fixes an issue with `Get-InstalledVcRedist` where is was not exporting only the installed Redistributables by default
* Renames `Test-VcRedistDownload` to `Test-VcRedistUri` to better align with function purpose
* Changes the `Download` property to `URI` in the Visual C++ Redistributable manifest
* Fixes install command lines in the Visual C++ Redistributable manifest that were using `noreboot` instead of `norestart`
* Adds internal validation when creating a drive mapping to an MDT deployment share
* Removes private functions that were not being used or providing critical functionality

## 3.0.338

* Update for VcRedist 2022 version `14.34.31931.0`
* Adds `Test-VcRedistDownload` - tests whether the download URLs from exist VcRedist passed from `Get-VcList` are available
* Fixes an issue in `Update-VcMdtApplication` where is was not correctly updating the existing applications with the new version properties

## 3.0.337

* Update for VcRedist 2022 version `14.32.31332.0`

## 3.0.336

* Update for VcRedist 2022 version `14.32.31326.0`

## 3.0.335

* Adds `Import-VcIntuneApplication` to import the Visual C++ Redistributable into a target Microsoft Intune tenant. For this release, adding assignments to the application via `Import-VcIntuneApplication` is not supported. The function will return the Intune application objects that can be used to add assignments with the `Add-IntuneWin32AppAssignmentAllDevices` function in `IntuneWin32App`
* Adds private function `New-TemporaryFolder`
* Updates tests for new functions
* Updates documentation for `Import-VcIntuneApplication`

## 3.0.320

* Update for VcRedist 2022 version `14.31.31103.0`

## 3.0.315

* Update for VcRedist 2022 version `14.30.30708.0`
* Update for VcRedist 2019 version `14.29.30139.0`

## 3.0.307

* Updated online help pages to [https://vcredist.com/](https://vcredist.com/)

## 3.0.302

* Maintenance release - addresses issues identified by PSScriptAnalyzer and code style improvements

## 3.0.292

* Adds support for Visual C++ Redistributable for Visual Studio 2022, version `14.30.30704.0`
* Moves the `Visual C++ 2010 Service Pack 1 Redistributable Package MFC Security Update` to the unsupported list of Redistributables

## 3.0.281

* Update for VcRedist 2019 version `14.29.30135.0`

## 3.0.273

* Update for VcRedist 2019 version `14.29.30133.0`
* Fixes an issue with `Import-VcConfigMgrApplication` that produces an error `String was not recognized as a valid DateTime`. Function now uses the short date/time format of the current session when importing the application
* Updated `New-VcMdtBundle` and `Update-VcMdtBundle` to use the short date/time format of the current session when creating or updating the bundle

## 3.0.271

* Update for VcRedist 2019 version `14.29.30040.0`

## 3.0.263

* Update for VcRedist 2019 version `14.29.30037.0`
* Updates module to use external help MAML-based help with platyPS to make updating help content easier
* General code improvements across various functions
* Update module for documentation site updates

## 3.0.255

* Updates the VcRedist manifest for VcRedist 2019 `14.28.29914.0`
* Adds `Path` property to output from `Save-VcRedist` that includes the path to the downloaded VcRedist

## 3.0.251

* IMPORTANT: This release moves the Visual C++ Redistributable 2008 to the list of unsupported Redistributables and therefore will not be returned by default by `Get-VcList`. See the documentation on [how to retrieve the supported and unsupported list of Redistributables](https://vcredist.com/get-vclist.html)
* Fixes an issue when passing the list of Redistributables to `Install-VcRedist` via the pipeline [#77](https://github.com/aaronparker/VcRedist/issues/77)
* Fixes an issue with the output from `Save-VcRedist` where it would fail to return the list of Redistributables to the pipeline when run a second time

## 3.0.243

* Fix an issue in `Get-VcList` where it fails when exporting an unsupported Visual C++ Redistributable
* Sort the list of Visual C++ Redistributables passed to `Install-VcRedist` by version number so that Redistributables are installed in order from oldest to newest
* Update `Save-VcRedist` to not throw when attempting to download a Visual C++ Redistributable URL that returns a 404, so that it will continue to download the remaining Redistributables. See the [known issues](https://vcredist.com/known-issues.html) for Redistributables that are no longer available for download
* Update `Install-VcRedist` to not throw when a Redistributable installer is unavailable in the target path and continue to install the remaining Redistributables. This allows this function to continue the install process when specific Redistributables are not downloaded by `Save-VcRedist`
* Update `Uninstall-VcRedist` for pipeline support correctly. This enables commands such as `Get-InstalledVcRedist | Uninstall-VcRedist`

## 3.0.238

* Updates the major version to 3 due to the introduction of a breaking change
* Changes the folder structure used when downloading VcRedists and importing into MDT or ConfigMgr. Structure is now: `Release\Version\Architecture`. For example: `2019\14.28.29913.0\x64`. This change has been introduced to allow importing VcRedist installers into ConfigMgr and Microsoft Intune as distinct application versions that can be used to supersede earlier versions and upgrade target PCs
* Updates `Import-VcMdtApplication` to import VcRedist applications with new folder structure and naming convention. Applications will be created in the following format: `Visual C++ Redistributable Release Architecture Version`, for example: `Visual C++ Redistributable 2019 x86 14.28.29913.0`
* Validates previous changes in `Import-VcConfigMgrApplication` that import VcRedist applications with new folder structure and naming convention. Applications will be created in the following format: `Visual C++ Redistributable Release Architecture Version`, for example: `Visual C++ Redistributable 2019 x86 14.28.29913.0`
* Fixes an issue in `Import-VcConfigMgrApplication` when copying the VcRedist setup executable into the ConfigMgr deployment share via robocopy that reported an error even where it had successfully copied the target executable. Addresses issue: [#63](https://github.com/aaronparker/VcRedist/issues/63)
* Updates `Import-VcConfigMgrApplication` to copy the VcRedist setup executables individually instead of copying the entire VcRedist download folder (saved with `Save-VcRedist`). This allows for individual installers to be imported with only the content required for each version
* Adds parameter `-NoProgress` to `Save-VcRedist` to allow for suppressing `Invoke-WebRequest` download progress while using the `-Verbose` parameter. Download speed if affected when `Invoke-WebRequest` displays the download progress
* Updates inline help across various functions
* Various clean-up of code for robustness, error checking and spelling

## 2.0.231

* Updates the VcRedist manifest for VcRedist 2019 `14.28.29913.0`
* Adds the `UninstallKey` property to the VcRedist manifest for use with adding detection methods for 32-bit or 64-bit Registry keys
* Adds the `UninstallKey` to `Get-InstalledVcRedist` to assist with determining application detection methods (e.g. with ConfigMgr, Intune etc.)
* Updates `Import-VcConfigMgrApplication` with:
  * Updates application name in the format: `Visual C++ Redistributable 2010 x64 10.0.40219.325`
  * Updates application detection method to detect target Registry key (in the correct 32-bit or 64-bit Registry). Addresses issue: [#58](https://github.com/aaronparker/VcRedist/issues/58)
  * Adds parameter `-NoCopy` to allow import of VcRedist applications into without needing to copy content to the ConfigMgr deployment share
* Various clean-up of code and spelling

## 2.0.218

* Update VcRedist `2019` to `14.28.29325.2`
* Fix an issue where `Save-VcRedist` was not returning downloaded VcRedists details to the pipeline
* Adds private function `Get-DigitalSignature` to return digital signature / certificate info from VcRedist installers via `Get-FileMetadata`

## 2.0.214

* Update VcRedist `2019` to `14.27.29112.0`
* Update VcRedist `2017` to `14.16.27033.0`
* Update `Import-VcConfigMgrApplication` to support spaces in paths with ROBOCOPY
* Rename `Master` branch to `Main`

## 2.0.209

* Update VcRedist `2019` to `14.27.29016.0`
* Update `Uninstall-VcRedist` to ensure a VcRedist uninstall does not trigger a reboot

## 2.0.203

* Update for VcRedist `2019` version `14.26.28720`
* Automate updating the `VcRedist` manifest for new `2019` releases
* Update functions with new evaluations from `PSScriptAnalyzer`

## 2.0.183

* Fixes an issue where `Get-InstalledVcRedist` was not returning installed VcRedists due to incorrect RegEx match. Improve code that filters output with the `ExportAll` parameter

## 2.0.181

* `Import-MdtModule` - simplify code and ensure exception is thrown when module cannot be loaded
* `Get-InstalledVcRedist` - update filtering for Redistributables and update code style
* `Save-VcRedist.ps1` - update inline help, remove use of `Start-BitsTransfer` (now only uses `Invoke-WebRequest`), force use of TLS 1.2, fix reference to `ProxyCredential` parameter, fix output of downloaded VcRedists to the pipeline
* `Update-VcMdtApplication.ps1` - ensure correct path in verbose output, fix issue with VcRedist executables not being copied to the MDT deployment share
* `Update-VcMdtBundle` - update inline help, update approach to finding the existing VcRedist bundle to fix an issue where the bundle isn't in the default location, update approach to updating bundle properties
* Update Pester tests for public functions

## 2.0.174

* Add `$ProgressPreference = "SilentlyContinue"` to `Save-VcRedist for faster downloads
* Update manifest to support VcRedist 2019 `14.25.28508.3`
* Update module description
* Export variable `VcManifest` for future use

## 2.0.168

* Updates the manifest for VcRedist 2019 `14.24.28127.4`
* Updates to `Import-VcConfigMgrApplication` for UNC path and ConfigMgr module validation
* Updates to `Export-VcManifest` to export entire manifest. Working toward automatic updates to the manifest with new VcRedist releases

## 2.0.163

* Update the manifest for VcRedist 2019 version `14.23.27820.0` for Visual Studio 2019 `16.3`

## 2.0.161

* VcRedists imported into the MDT deployment share don't have the `Hide this application in the Deployment Wizard` option enabled
* Added `-DontHide` parameter to `Import-VcMdtApplication` to not hide applications in the MDT Deployment Wizard

## 2.0.158

* Add default path for `-Path` parameter in `Save-VcRedist` and `Install-VcRedist` to address [#53](https://github.com/aaronparker/vcredist/issues/53) and ensure function works when parameter is not specified
* Add Begin,Process,End to fix pipeline support in `Save-VcRedist`, `Install-VcRedist`, `Import-VcConfigMgrApplication`, `Import-VcMdtApplication`, `Update-VcMdtApplication` and `Update-VcMdtBundle` and address [#53](https://github.com/aaronparker/vcredist/issues/53)
* Add function `Uninstall-VcRedist` to manage uninstalling VcRedists
* Update Pester tests for Public functions

## 2.0.147

* Add basic proxy support to `Save-VcRedist`
* Update output for `Import-VcMdtApplication`, `New-VcMdtBundle`, `Update-VcMdtApplication`, `Update-VcMdtBundle` to export all application properties
* General code formatting and quality updates - use of full type names and cmdlet/function parameters, parameter splatting
* Update verbose output messages
* Consistent parameter declaration on Public functions
* Additional Try/Catch statements for better handling of exceptions
* Remove Begin/Process/End statements from functions that don't need to support multiple objects on the pipeline
* Move module manifest location from `/Manifest` to top level module folder and update `Get-VcList` to reflect new location
* Update AppVeyor integration and scripts layout

## 2.0.140

* Update the manifest for VcRedist `2019` version `14.21.27702.2` for Visual Studio 2019 `16.1`

## 2.0.138

* Fixed issue [#45 Blank Dependency entry on Apps imported from Import-VcMdtApplication](https://github.com/aaronparker/VcRedist/issues/45)
* Fixing issue when importing VcRedists into ConfigMgr [#47](https://github.com/aaronparker/VcRedist/issues/47)

## 2.0.132

* Simplify version semantics to major.minor.build
* Add VcRedist `2019` to the manifest
* Convert the manifest to JSON for easier management and simpler code
* Update function `Get-VcList` to support JSON manifest format
* Combine VcRedists into a single manifest
* Rename `Get-VcRedist` to `Save-VcRedist`
* Rename `Import-VcCmApp` to `Import-VcConfigMgrApplication`
* Rename function `Export-VcXml` to `Export-VcManifest`
* Rename `Import-VcMdtApp` to `Import-VcMdtApplication`
* Split function `Import-VcMdtApplication` into `Import-VcMdtApplication`, `Update-VcMdtApplication`, `New-VcMdtBundle`, `Update-VcMdtBundle` to simplify code and provide more robust functions
* Update HelpUri property on each function
* Update `Get-InstalledVcRedist` to export additional properties including `Release` and `Architecture`
* Add private functions `New-MdtApplicationFolder`, `New-MdtDrive`
* Update function `Get-VcList` with `-Export` parameter for `All, Supported, Unsupported`
* Add ability to filter `Get-VcList` output with `-Release` and `-Architecture`
* Fix pipeline support for `Install-VcRedist`, `Import-VcMdtApplication` and `Import-VcConfigMgrApplication` to accept output from `Get-VcList` on the pipeline
* Remove `-Release` and `-Architecture` parameters from `Install-VcRedist`, `Import-VcMdtApplication` and `Import-VcConfigMgrApplication`. Use `Get-VcList` to filter for release and architecture instead
* Update Pester tests for public and private functions

## 1.5.2.98

* Update manifests with correct details for VcRedist 2017 `14.16.27027.1`. v1.5.1.95 included the incorrect manifest commit.

## 1.5.1.95

* Update manifests with VcRedist 2017 `14.16.27024.1`
* Update module to export alias `Save-VcRedist` for `Get-VcRedist`. Next major version will rename `Get-VcRedist` to `Save-VcRedist`
* Change `-VcList` to use `[PSCustomObject]` instead of `[array]` in `Import-VcCmApp` and `Import-VcMdtApp`
* Update module icon to use new Visual Studio 2019 icon

## 1.5.0.92

* Added private function `Import-MdtModule` to improve MDT module loading code
* Update `Import-VcMdtApp` for more robust error checking
* Update private function `Get-ValidPath` to avoid errors on invalid path
* Update manifest with VcRedist 2017 version `14.16.27024.1`

## 1.4.3.88

* Fix private function `Get-Bitness` to ensure only single output when using no parameters or with `-Architecture`

## 1.4.2.85

* Fixed incorrect working directory when importing VcRedists into MDT in `Import-VcMdtApp`

## 1.4.1.79

* Add private function `Invoke-Process` (by Adam Bertram)
* Update `Install-VcRedist` to use `Invoke-Process` for better `Start-Process` handling
* Fix Resolve-Path / TrimEnd in private function `Get-ValidPath`
* Fix relative path issue in `Import-VcCmApp` * closes issue [#24](https://github.com/aaronparker/vcredist/issues/24)
* Bundle added to MDT now adds Redistributables as dependencies in order from oldest to newest
* Splatting arguments in `Install-VcRedist`, `Import-VcMdtApp`, `Import-VcCmApp`
* Code formatting updates
* Documentation updates

## 1.4.0.69

* Update manifests for latest `2017` release, version `14.15.26706.0`
* Update manifests with silent install command line arguments
* Added `-Silent` switch to `Install-VcRedist`, `Import-VcMdtApp` & `Import-VcCmApp` to support optional silent install command line arguments
* Added private function `Get-Bitness` to support determining processor architecture of current OS
* Update `Install-VcRedist` to avoid installing 64-bit Redistributables on 32-bit Windows
* Removed pipeline support for `-VcRedist` parameter in `Install-VcRedist`, `Import-VcMdtApp` & `Import-VcCmApp`. Passing output from `Get-VcList` to these commands is not working correctly. Pipeline support may be added back in a future release
* Removed `2015` Redistributables from default value for `-Release` parameter for `Install-VcRedist`, `Import-VcMdtApp` & `Import-VcCmApp` functions to avoid installing `2015` then `2017` Redistributables that are the same major release version

## 1.3.7.60

* Update manifests with `2013`, version `12.0.40664`
* Added `UninstallString` to function `Get-InstalledVcRedist` output
* `Get-VcList` will attempt to match the VcRedist version in the manifest to the `Product Version` property on an existing downloaded file. If the manifest has a higher version, the file will be re-downloaded
* Added private function `Get-FileMetadata` to support retrieving `Product Version` from downloaded file
* Update logic in `Install-VcRedist` when querying for installed VcRedists

## 1.3.6.56

* Add `Get-InstalledVcRedist`, using private function `Get-InstalledSoftware`. Closing issue [#18](https://github.com/aaronparker/vcredist/issues/18) with feature request for this function. `Get-InstallSoftware` function by [Adam Bertram](https://4sysops.com/archives/find-the-product-guid-of-installed-software-with-powershell/)
* Update manifests with correct ProductCodes
* Update documentation

## 1.3.5.48

* Update manifests with `2017`, version `14.14`
* Update manifests with `<Version></Version>` to enable better install logic e.g. skipping installing `2015` over `2017`

## 1.3.4.45

* Fix import of Redistributables with correct `x86`, `x64` platform selection in MDT application in `Import-VcMdtApp`
* Fix import of Redistributables into a folder specified by -AppFolder where the folder already exists in `Import-VcMdtApp`

## 1.3.3.39

* Update manifests with `2017` `14.13.26020` release
* Update module `ReleaseNotes` property with a link to changelog [https://vcredist.com/change-log](https://vcredist.com/change-log)
* Update functions with explicit `Write-Output`

## 1.3.2.35

* Code formatting updates
* Use `Join-Path` to build folder/file paths to better work on PSCore
* Pester tests updates
* Version update to better align with feature changes

## 1.3.1.4

* Fixes to ConfigMgr application import

## 1.3.1.2

* Add `-Bundle` to `Import-VcMdtApp` to create an Application Bundle with the Redistributables as dependencies. Redistributables will be hidden so that only the Bundle is selectable in the deployment wizard
* Updating simple Pester tests and getting Appveyor integration working
* Cleanup inline help
* Generated external help with platyPS

## 1.3.1.0

* Added function `Import-VcCmApp` for importing Visual C++ Redistributables into ConfigMgr.

## 1.3.0.0

* Refactored into a PowerShell module to simplify coding and publishing to the PowerShell Gallery.
