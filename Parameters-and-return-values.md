What is there to say about parameters and return values? Quite a bit as it turns out! 

As with everything else, it helps to understand how things work "under the hood" in order to motivate the recommendations.  

One important piece of "under the hood" information is that x86_64 architecture has 16 general purpose registers that can each hold a 64-bit scalar.  These registers are used for local variables, intermediate results, and for passing parameters to functions and grabbing returned results.  The x86_64 ABI (application binary interface) specifies that the first six parameters that _can_ fit into registers are passed via six specific registers (doesn't matter what they are, just that there are six of them) and the rest are passed via stack memory.  The same ABI specifies that a single 64-bit result can be returned via a register but that larger results must be returned via stack memory.  Registers are faster than memory--there is overhead of an additional instruction in both the caller and callee, and these additional instructions are a `STORE` and a `LOAD` which are somewhat more expensive than instructions like `ADD`--and so the goal is to maximize the use of registers and minimize the use of stack memory in the function call process.

Another important piece of "under the hood" information oIn terms of compiler optimizations, passing parameters by pointer/reference interferes with compiler optimizations in the caller because the caller cannot keep a variable that is passed by pointer/reference in a register across a call--there is no such thing as a pointer/reference to a register and the callee could have changed the value.  

## Optional Arguments

## Pointer vs. Reference

There are three different types of parameters.  