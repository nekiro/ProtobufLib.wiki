#### 1. Install the required software

To compile on Windows, you will need to download and install:
* [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/) (compiler, make sure to install with the English language pack)

#### 2. Set up vcpkg

To open Powershell navigate to your desired directory and choose `Open PowerShell window here` (shift + right click).

If you prefer `cmd` (command prompt) click on your `Start` windows button or just use the windows key on your keyboard and search for `cmd` then navigate to your desired directory using `cd` e.g. you want to have your vcpkg folder on root of your C drive:
```
cd C:\
```
then you can safely proceed with configuring vcpkg (may require administrator elevation)
```
git clone https://github.com/Microsoft/vcpkg && cd vcpkg && .\bootstrap-vcpkg.bat && .\vcpkg integrate install
```

#### 3. Build

1. **Open `ProtobufLib.vcxproj`**. This should launch Visual Studio.

2. Choose build configuration from the drop downs (Debug or Release and Win32 or x64). For best performance choose Release & x64.

3. To start compiling **press F7**.

### NOTE library configuration must match with your program configuration (if you were to link that library in destination project)