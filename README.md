# KallGraph

KallGraph is based on LLVM & SVF, first we need to build and set LLVM/SVF properly.

We use [LLVM 14.0.6](https://github.com/llvm/llvm-project/releases/tag/llvmorg-14.0.6), to build, follow the instructions:
https://releases.llvm.org/14.0.0/docs/CMake.html
For better performance, build with -DCMAKE_BUILD_TYPE=Release

We use SVF-2.5 (included a patched version), following the command:
```
cd SVF-2.5
(Specify your LLVM-14 path by set(ENV{LLVM_DIR} /path/to/your/llvm-14.0.6.build/lib/cmake) in the root CMakeLists.txt)
source ./build.sh
cd ..
```

Before running KallGraph, make sure you have compiled target programs' LLVM IRs, and put those IR paths in a file like src/sample_input/bc.list, we give an example as follows to use MLTA IRDumper to build linux-6.5 IRs.

[MLTA](https://github.com/umnsec/mlta) provides a decent tool to compile LLVM IRs for Linux kernels, to use them, following commands:
```
git clone https://github.com/umnsec/mlta.git
cd mlta/IRDumper
(In the Makefile, change the LLVM_BUILD to /path/to/your/llvm-14.0.6.build)
make
cd ..
(Consider replacing MLTA's irgen with our modified irgen.sh, and setup paths correctly)
chmod +x irgen.sh
./irgen.sh
```

Since we are compiling LLVM IRs not binaries, there will be lots of compilation errors for binaries, but it won't effect the output of IRs.

To get the bc.list under the folder of linux source code:
```
find ./ -name "*.bc" ! -name "*timeconst.bc" > bc.list
```

Later on, just use the path to this bc.list as one of the input of KallGraph.

Now we have both LLVM-14 and SVF-2.5, please set them properly also in the root CMakeLists.txt of KallGraph.

Build KallGraph:

```
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j 4
cd ..
```

Run KallGraph (don't forget to use symbol '@' before the /path/to/bc.list):
```
build/bin/KallGraph @src/sample_input/bc.list -OutputDir=src/sample_output/ -ThreadNum=64
```

The output callgraph is at /path/to/OutputDir/callgraph

The eKCFI LLVM 16 port also writes `ekcfi-final.jsonl` in the timestamped
run directory before logging `[analysis done]` for a whole-program run.
It serializes the final graph, not a second analysis. Each record identifies
the call by bitcode module, IR function, and zero-based block/instruction
indices; `site` is the debug file:line and `type` the optional KCFI operand.
Each target has its IR name, module and definition location (`null` without
debug info). An external declaration uses the definition selected by **this
SVF run**, not a new symbol search or a claim about the final linker binding.
When multiple raw targets resolve to one `Function`, `occurrences` is their
count (otherwise one); `declarations`
identifies each resolved declaration's original name and module. Unbound
declarations and functions from the external model are marked as errors
for binary projection, not treated as kernel functions. The original
name-only `callgraph<N>` files remain available. Neither record order nor
target order denotes a preference. The footer counts instructions and
**raw** edges, before grouping.

The port defaults to the authors' struct shortcut rule: named struct/union,
then the original anonymous-type fallback. LLVM 16 literal structs have no
name. `-legacy-fork-shortcuts` selects the evaluated fork's additional
debug-derived shortcut keys (including its double prefixes) and its narrower
fallback. Use the saved outputs for historical
comparisons; neither setting fixes SVF's multi-module symbol selection.
Worker queries now read the cast and shortcut tables without inserting empty
entries. This prevents a worker race, not variation in SVF's earlier choice
of multi-module definitions. Even `-ThreadNum=1` is not a reproducibility
guarantee; archive the raw graph used for a comparison.

Please cite the following research paper:
```
@inproceedings{li2025redefining,
  title={Redefining Indirect Call Analysis with KallGraph},
  author={Li, Guoren and Sridharan, Manu and Qian, Zhiyun},
  booktitle={2025 IEEE Symposium on Security and Privacy (SP)},
  pages={2734--2752},
  year={2025},
}
```
