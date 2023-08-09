This is The Browser Company's view of upcoming work for Swift on Windows, weakly ordered from highest to lowest priority.

## Build script unification (local and CI)
Transitioning from [`build-windows-toolchain.bat`](https://github.com/apple/swift/blob/main/utils/build-windows-toolchain.bat) to [`build.ps1`](https://github.com/compnerd/swift-build/blob/main/build.ps1) as a more fully-featured build script that can be used for both local and CI builds. This involves transitioning the Apple CI to Visual Studio 2022 and fixing some MAX_PATH issues arising from a newer version of Python.

## C++ interop
C++ interop has been enabled in 5.9 and is likely going to play a larger role in the use of Swift in the compiler.  Although we are closer to parity with recent improvements, exceptions and trivial types with non-trivial dtors are still unsupported.  Getting to parity and then working on adding additional functional improvements like virtual method dispatch would simplify C++ interop usability for consumption of dependencies as well was enable Swift in the compiler.

## Library support in the Swift package manager
SPM only uses static linking even when specifying `.dynamic`. This is problematic because binaries end up running into the PE/COFF exports limits, it inflates the toolchain size with duplicated code, and causes linking warnings during builds.

## Swift code in the compiler
More and more parts of the Swift compiler are written in Swift and currently excluded from the Windows build. Supporting this will unblock new optimizations, regular expression support, new error diagnostics, and ensure that Swift on Windows evolves alongside other platforms, but it will require more space in CI could make build times longer.

## ARM64 support
- Fix bad code generation issues
- Produce official ARM64 builds
- Investigate 1h pauses during ARM64 builds

This would unblock using Swift on Windows on Apple hardware via Parallels, which would be useful to macOS-based engineers at Apple and The Browser Company.

## Deeper Code Signing support
As part of distributing Swift based code, it is important to ensure that the language runtime (and compiler) is not tampered with.  Code Signing ensures that the binary being distributed can be trusted.  We currently sign:
- the cabinet containing the content
- the MSI
- the bootstrap engine
- the bootstrap program

It is advisable to further deepen the chain of trust by signing the individual DLLs and EXEs even though the cabinet itself is signed at the origin.

## Docker images

## More test suites in CI
We only run a subset of test suites in CI. Among the missing are: [swift-llbuild](https://github.com/apple/swift-llbuild), [sourcekit-lsp](https://github.com/apple/sourcekit-lsp) and [swift-package-manager](https://github.com/apple/swift-package-manager).

## Installer improvements
- Merge modules for runtime redistribution
- Online installer support
- Feature selection

## Complete XCTest support

## Porting DocC

## Porting backtrace

## Fixing cross compilation to Windows

## Improved PDB support for tooling like WPA
The PDBs produced by the Swift compiler are currently too incomplete to support existing Windows tooling like the Windows Performance Analyzer.

## Toolchain build performance investigation
The Windows build has slowed down over the last many months and is now occasionally running into timeouts.

## Toolchain size inflation investigation
The toolchain has been ballooning in size and the installer is now well over 400 MB.

## Bootstrapping the Swift Package Manager
The Swift package manager needs to be built with itself, as on macOS.

## nuget support for Swift Package Manager
The nuget package manager is the default package manager for .NET and is often used to shuffle around binary packages on Windows.  It would be useful to have this be available as part of a system provider to allow us to have SPM be able to consume nuget packages as system provided packages.

## Migrating to SwiftFoundation

## Improving debugging async/await frames on Windows

## Code generation for 16-bit floating point values

## CMake support for Swift modules

## Software Bill of Materials (SBOM)
For securing against supply chain attacks.