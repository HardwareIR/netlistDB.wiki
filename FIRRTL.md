# FIRRTL

[FIRRTL](https://github.com/freechipsproject/firrtl) is libary and simple and **incomplete** HDL. The library is written in Scalla. The language is easy to parse and ANTLR4 grammar is provided. It uses external annotations and verilog modules to implement what is not possible in base language.

* GIT: https://github.com/freechipsproject/firrtl
* License: Custom
* Internal representation: Hierachical IR + netlist (netlist of processes equivalent)
* Optimization alg. paradigm: walker

## Internal representation
* https://github.com/freechipsproject/firrtl/blob/master/src/main/scala/firrtl/ir/IR.scala
* The IR is simple but it is often required to build graph for IR part.