
* [Introduction] (overview#introduction)
* [Features](overview#features)
* [Script Flow](overview#script-flow)
* [Use Cases and Examples](overview#use-cases-and-examples)

# Introduction
Symbolic circuit solver is a Python script, that finds a solution to linear circuits. Parameters of circuit like resistance values or voltage source values etc. could be provided on input netlist as numeric values or, what is main feature of this utility, as symbols, which would be present in output expresion. So it is possible to derive analytical expresions for things like transfer function from input to output. Only linear circuits can be solved with this script, so for the active elements you would have to provide their linear models. 

Script relies heavly on 3rd party libraries, which need to be present in your Python enviourment in order to work correctly. Those are:

* [Sympy](www.sympy.org) - a Python library for symbolic mathematics.
* [Numpy](www.numpy.org) - package for scientific computing with Python
* [Matplotlib](matplotlib.org) - 2D plotting library

From the fact that symbolic computation is resource intensive only small netlist could be solved in relativly short time. Speed also depends on how many symbols one described their netlist with. Remember, more the variables and bigger the circuit, the harded it would be to draw any conclusions from exact answers the program would provide you. It's not a silver bullet for any circuit at hand.

# Features

* Input netlist in similar to spice netlist (subset of spice netlist 'gramar' with some differences)
* Solves netlist of arbitrary size
* Uses hierchical netlist and hierarchical node names and reference
* For parameters can use numeric values or symbols
* Plots DC sweeps of output as a function of one parameter, when provided a substitution for others
* Plots AC characteristics of output as a function of frequency
* Poles and zeroes showed as analytic functions of parameters in AC analysis

# Script Flow

The flow of a script is as follows:

1. Parse the input file, creating circuit object.
2. If there are include commands inside the file parse those as well, treating them as their interior was inside the original file.
3. Instatiate the circuit, by first evaluating the values of parameters and instantiating each element and subcircuits contained by the circuit.
4. Solve the circuit, by first solving subcircuits, up to the unknow conditions on port nets, and then solving the values of nodal voltages of all inner nets of the circuit using partial solution of it's subcircuits.
5. Do all the analysis and measures which was declared in input files. Analysis and measure use the nodal voltage solutions derived in previus step. Answers will be provided in the output text file and png's for plots.
6. Terminate the script.

# Use Cases and Examples
Examples are provided in examples folder, where can be found example input netlist for which you can executed.