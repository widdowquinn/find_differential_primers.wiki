This page describes the current plans for development of the `find_differential_primers` codebase.

# Introduction

The `find_differential_primers.py` script was written to a specific request, and developed organically from that - it 'grew', rather than being 'engineered'. As a result, it's not the most flexible or well-organised codebase.

This roadmap describes how I would like to progress future development of this codebase, almost from the ground up.

# Design

## Overview

The procedure for finding differential primers is essentially a 'pipeline' - input data goes in (a set of sequences and classifications of those sequences), is subjected to a series of processes, and output data is delivered (a set of primers that are predicted to distinguish between the sets of sequences defined in the inputs).

The series of processes is, in principle, flexible. It comprises a number of conceptual stages that could, in practice, be performed in any of several different ways, by any of several different software tools. The current script does not manage this flexibility well: it runs with a single command, where flags/options need to be set over multiple lines to control exectaion of each stage. For the same reason, it is inflexible regarding reuse of existing output from any stage (without recalculation).

**A major focus of this redesign is therefore the user interface.**

A common style of interaction for packages that implement multiple stages in a process - potentially in arbitrary order, and taking advantage of precalculated datasets - is to use a subcommand model, like `git`. This would also enable us to have 'pipelining' commmand scripts that execute complete pathways with alternative steps, e.g.

```bash
# example potential pipeline command script
pdp.py process -i input.conf -o sequences/
pdp.py prodigal -i sequences/
pdp.py eprimer3 -i sequences/
pdp.py bwa_in_silico -i sequences/
pdp.py classify -i sequences
```

Many of the tools that are used in the primer design are employed several times across multiple datasets. This is an obvious target for parallelisation. The existing codebase allows for parallel execution with Python's `multiprocessing` module, but `SGE/OGE` capability was never implemented. This would be very useful to have, and a flexible approach to parallelisation: generating lists of the required commands and then passing these to the appropriate scheduler mechanism, is desirable.

**The parallelisation strategy is to generate command-lines for external tools, and pass these to an appropriate scheduler**

The major time bottleneck in the original script is the *in silico* hybridisation. This is currently performed with the `EMBOSS` `primersearch` package, whose algorithm is rather slow. Alternative, faster methods are possible, but not - to my current knowledge - implemented in a standalone tool. We could massively improve runtimes if we were to develop an alternative approach.

**A major target of this redesign is to speed up the *in silico* hybridisation step.**