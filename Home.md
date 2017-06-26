# SPIR and SPIR-V

'SPIR' is the original 'thing', that was based directly on LLVM bytecode. 'SPIR-V' is the later 'thing', that is orthogonal to llvm bytecode, but based loosely on llvm 3.2.

## Version history:

In order of earlier to later:

- SPIR 1.2
- SPIR 2.0
- SPIRV 1.1
- SPIRV 1.2

## Repositories

- [SPIR](https://github.com/KhronosGroup/SPIR/tree/spirv-1.1):
  - contains the `clang` compiler, that can take eg OpenCL source-code, and output SPIR-V binary form
  - be careful to choose teh appropriate branch: by default it chagnes to `spir_12`, which is not SPIR-V, and is pretty old
  - the branch for the latest vailable verison of SPIR-V is [spirv-1.1](https://github.com/KhronosGroup/SPIR/tree/spirv-1.1)
- [SPIRV-LLVM](https://github.com/KhronosGroup/SPIRV-LLVM/tree/khronos/spirv-3.6.1):
  - fork of llvm
  - contain LLVM <-> SPIR-V converter
  - serves as a foundation for LLVM-based front-end compilers targeting SPIR-V
- [SPIRV-Tools](https://github.com/KhronosGroup/SPIRV-Tools/tree/spirv-1.1-rev1)
  - contains assembler and disassembler, to convert between SPIR-V binary and textual form
  - SPIR-V validator
  - binary parser, usable from C/C++ code, to read SPIR-V binary files
- [SPIRV-Headers](https://github.com/KhronosGroup/SPIRV-Headers)
  - header files for various languages.
  - JSON files describing the grammar for the SPIR-V core instruction set
  - The XML registry file
- [SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross)
  - library for performing reflection on SPIR-V and disassembling SPIR-V back to high level languages

## Building the various tools etc

- download and build SPIR and LLVM-SPIRV, following [this guide](https://github.com/KhronosGroup/SPIR/issues/44#issuecomment-231657377)
- build SPIRV-Tools, following [SPIRV-Tools build guide](https://github.com/KhronosGroup/SPIRV-Tools/tree/spirv-1.1-rev1#build)

## I want to ...

### Compile OpenCL to SPIR-V

- See [creating-spir-v-binaries](https://github.com/KhronosGroup/SPIR/tree/spirv-1.1#step-6-creating-spir-v-binaries)

### Convert between SPIR-V and llvm bytecode, in either direction

- see [run instructions for llvm SPIR-V](https://github.com/KhronosGroup/SPIRV-LLVM/tree/khronos/spirv-3.6.1#run-instructions-for-llvm-spirv)

### Read SPIR-V from C++

- you can use the `llvm::ReadSPIRV` function, in the [SPIRV-LLVM](https://github.com/KhronosGroup/SPIRV-LLVM/tree/khronos/spirv-3.6.1) repo, in the [llvm/Support/SPIRV.h](https://github.com/KhronosGroup/SPIRV-LLVM/blob/abe0f14fd9767fb244b9a5f4f2428ebf23a9aabb/include/llvm/Support/SPIRV.h#L100) header:
```
#include "llvm/Support/SPIRV.h"
...
    llvm::LLVMContext Context;
    std::ifstream IFS("somefile.spv", std::ios::binary);
    llvm::Module *M;
    std::string Err;

    if (!llvm::ReadSPIRV(Context, IFS, M, Err)) {
        llvm::errs() << "Fails to load SPIRV as LLVM Module: " << Err << '\n';
        return;
    }
```
- there is also a [binary parser](https://github.com/KhronosGroup/SPIRV-Tools/blob/7b33485f6e57a3020e66b9aadacf784739c5fec4/include/spirv-tools/libspirv.h#L425-L430), available in the `SPIRV-Tools` repo
  - note that you probably need the opcode headers, from [SPIRV-Headers](https://github.com/KhronosGroup/SPIRV-Headers/blob/63e1062a194750b354d48be8c16750d7a4d0dc4e/include/spirv/1.0/spirv.h#L644)
  - [very simple example](https://github.com/hughperkins/pub-prototyping/blob/46e93662e33eb12b207a829c2bcd1d26ca8d7f21/spirv/test_spir_cpp.cpp), to get you started
  - [better (c++) example](https://github.com/KhronosGroup/SPIR/issues/72#issuecomment-310914229)

I'm not sure the difference between these, but I assume that:
- the SPIRV-LLVM `ReadSPIRV` function allows one to bring the full power of `llvm` to bear on parsing and walking the tree
- the `SPIRV-Tools` method possibly is lighter-weight, does not need one to link with llvm?