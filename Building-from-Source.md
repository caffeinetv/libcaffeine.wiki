# Building from Source
`libcaffeine` comes in two flavors: prebuilt binaries, and raw source code. This page covers how to convert the latter into actual binaries.

## Windows
### Requirements
* Windows 10 64bit (Windows 7 also works)
* Git
* CMake (most recent version)
* Either:
  * Visual Studio 2017 with [LLVM Compiler Toolchain Extension](https://marketplace.visualstudio.com/items?itemName=LLVMExtensions.llvm-toolchain) and [LLVM Tools](https://releases.llvm.org/)
  * Visual Studio 2019 with Desktop C++ tools installed.
* 7-Zip or a 7z compatible Archiver

### Steps
1. Download compatible WebRTC binaries from [here](https://github.com/caffeinetv/webrtc/releases/download/v70.2-libcaffeine/webrtc-prebuilt-windows.7z).  
`curl -kL "<URL>" -f --retry 5 -o webrtc.7z`
2. Extract the downloaded WebRTC binaries to `third_party/webrtc`.  
`7z -othird_party/webrtc x webrtc.7z`
3. Download compatible libCURL binaries from [here](https://obsproject.com/downloads/dependencies2017.zip).  
`curl -kL "<URL>" -f --retry 5 -o obsdeps.zip`
4. Extract the downloaded libCURL binaries to `third_party/obsdeps`.  
`7z -othird_party/obsdeps x obsdeps.zip`
5. Enter the scripts directory.
6. Run `win-build.bat` and wait until all windows have disappeared.
7. Open either the 32-bit solution at `build32/libcaffeine.sln` or 64-bit solution at `build64/libcaffeine.sln`. To rebuild both for changes, just run the `win-build.bat` again.