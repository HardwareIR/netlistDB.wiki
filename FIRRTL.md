# FIRRTL

The [FIRRTL](https://github.com/freechipsproject/firrtl) (Flexible Intermediate Representation for RTL) Project provides a hardware circuit IR _for posedge-triggered, multi-clock domain, synchronous circuits_, an optimizing compiler, a Verilog backend emitter, and a [FIRRTL interpreter](https://github.com/freechipsproject/treadle).  The compiler is written in Scala. The language is easy to parse and ANTLR4 grammar is provided. Not all hardware constructs are supported (e.g., [asynchronous resets/#219](https://github.com/freechipsproject/firrtl/issues/219), [negative edge triggered logic/#695](https://github.com/freechipsproject/firrtl/issues/695)), but Verilog blackboxing provides a temporary workaround while development of these features is in progress. FIRRTL provides support for Annotations: arbitrary metadata attached to _specific_ circuit components. Annotations are not a part of the IR, but are passed along with the IR during compilation to direct and control FIRRTL transforms.

FIRRTL IR is the target of the [Chisel](https://github.com/freechipsproject/chisel3) language. Other front ends targeting the FIRRTL IR are available, e.g., [Yosys](https://github.com/YosysHQ/yosys) and [Magma](https://github.com/phanrahan/magma).

* GIT: https://github.com/freechipsproject/firrtl
* License: [BSD 3 Clause](https://github.com/freechipsproject/firrtl/blob/master/src/LICENSE.txt)
* Internal representation: AST
* Optimization alg. paradigm: multi-paradigm (but most passes walk the AST, compute modifications, and then apply)

## Internal representation
* [FIRRTL IR Specification Document](https://github.com/freechipsproject/firrtl/blob/master/spec/spec.pdf)
* https://github.com/freechipsproject/firrtl/blob/master/src/main/scala/firrtl/ir/IR.scala
* The IR is simple, but additional provided analyses (Instance Graph, Circuit Graph) enable more complex views necessary for optimization/transformation