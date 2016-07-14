Describes the input netlist file.

* [File Guidelines](Input-netlist#file-guidelines)
* [General single line syntax](Input-netlist#general-single-line-syntax)
* [Using Subcircuits](Input-netlist#using-subcircuits)

# File Guidelines
* Each file must end with '.ends' statement
* Unlike spice 1st line can be anything and isn't a title
* Parenthesis and quotes should always be matched
* other typical guidelines for spice netlist do apply

# General single line syntax
Each line in netlist is of the form:

line_header [positional_parameter_value ...] [parameter_name = named_parameter_value ...]

From the line_header we derive whether the line is a command or element definition. Commands 1st character is a dot '.' (For example .subckt), followed by the name of the command. Elements definition starts with a letter character, the letter defines what type of element it is. The parameters are all passed to the function appriopriate to the commad or to element instatiating function. Value of parameters could be word or numbers or expresions of those enclosed in brackets.

# Using Subcircuits

.subckt is a command that defines new subcircuit. All the elements and defintions enclosed in lines between .subckt and .ends will be part of new subcircuit. Subcircuits definitions could be nested.

Syntax:

.subckt port0 [port1 ...] subckt_name [param_name0 = param_value0 ...]

Last positional parameter is the name of the subcircuit, which must be unique. Rest of positional parameters are port net names. Named parameters are parameters used by subcircuit with their default values. While instatiating the subcircuit, one can reasign new value to the parameter or leave it on default value, by ommiting that parameter name in subinstance definition.

Subcircuit can be instatiated in circuit with following syntax:

Xsubinstance_name net_connected_to_port0 [net_connected_to_port1 ...] subckt_name [parameter_name = parameter_value ...]

X - means it's a subinstance element. Last positional parameter is the name of subcircuit being instantiated. Rest of positional parameters are names of nets that are connected to ports of subinstance. Number of ports in the definition of subcircuit and subinstance must agree. Named parameters are passed to subinstance during instatiating, and overwrite their default values.