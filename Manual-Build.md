Sometimes you just want to do things manually. If so, this is the page, which describes everything you need to do to get from zero to fully functioning Build Key.

## Prerequisites

There are several tools you'll need (or will be very helpful) if you plan to complete a manual build.

### Required

* [Windows Assessment and Deployment Kit](https://docs.microsoft.com/en-us/windows-hardware/get-started/adk-install) - this version should match, or at least support, the version of Windows you're deploying

* [Windows PE Add-On](https://go.microsoft.com/fwlink/?linkid=2166133) - be sure to download this add-on

### Recommended

* [Visual Studio Code](https://code.visualstudio.com/)

### Optional

If modifying or building any of the Build Tools, you'll need the following:

* [Visual Studio Community](https://visualstudio.microsoft.com/downloads/)

## Step-By-Step Instructions

### WinPE Environments

Reference | Path | Description
--- | --- | ---
`$BUILD_KEY_DIR` | `C:\repos\build-key` | Cloned local copy of the [Build Key](https://github.com/jbtyndall/build-key) project
`$WINPE_DIR` | `C:\winpe_amd64` | Working copy of WinPE files

* Open **Deployment and Imaging Tools Environment** as an administrator.

* Copy fresh WinPE files to `$WINPE_DIR`:

  ```
  copype amd64 C:\winpe_amd64
  ```

* Update the project's WinPE resources:

  ```
  
  ```

* Create the **PEUSB** and **PERESTORE** environments: