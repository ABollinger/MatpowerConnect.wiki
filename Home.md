# The MatpowerConnect Netlogo extension

## What is it?
MatpowerConnect is an extension for the agent-based modeling platform [Netlogo](https://ccl.northwestern.edu/netlogo/).  It allows for runtime linkage between Netlogo and the power systems simulation package [Matpower](http://www.pserc.cornell.edu//matpower/), enabling the execution of power flow calculations over an electricity network instantiated in Netlogo.  The extension uses Matpower's M-files for solving the power flow equations, but runs these files in the freely available, open source MATLAB clone GNU Octave.

## What software do I need to run the extension?
* Netlogo 5.0+ (download at https://ccl.northwestern.edu/netlogo/)
* Matpower 4.0 (download at http://www.pserc.cornell.edu//matpower/)
* GNU Octave (download at https://www.gnu.org/software/octave/)
* MatpowerConnect extension (https://github.com/ABollinger/MatpowerConnect/archive/master.zip)

## How does it work?
The MatpowerConnect extension consists of two key components.  The first of these is a set of Java classes, which (1) open a GNU Octave session, (2) translate the Netlogo inputs into a form understandable to GNU Octave, (3) pass these inputs to GNU Octave, (4) accept outputs from GNU Octave, (5) pass these back to Netlogo and (6) close the GNU Octave session.  

The second key component is a MATLAB M-file which accepts inputs from the Java classes and and calls on Matpower to solve the power flow equations.  This M-file - PowerFlowWrapper.m - first identifies and separates the constituent networks and processes these sequentially using Matpower.  This means that multiple networks (or isolated components within a single network) can be effectively handled by the extension.  

While the above-noted Java classes are compressed into a JAR file, PowerFlowWrapper.m is uncompressed and can easily be edited by any user familiar with the MATLAB language.  This allows users to modify and extend this code, and to take advantage of Matpower's advanced features, including AC power flow calculations and optimal power flow analysis.

## How can I use it?
In order to use the MatpowerConnect extension in a Netlogo model, place the following text at the beginning of your model code, and be sure the extension files are in a location where Netlogo will find them.

`extensions[matpowerconnect]` 

The MatpowerConnect Extension accepts as input a list, and receives as output a list.  Netlogo code for passing the input list to the extension and accepting the output is as follows:

`set <output-list> matpowerconnect:octavetest <input-list>`

The input list contains all of the necessary information for Matpower to perform power flow calculations over a defined electricity network.  The input list includes 5 elements, in the following order:

1. The base MVA (usually set to 100)
1. The bus matrix: A list describing the properties of buses (nodes) in the system
1. The generator matrix: A list describing the properties of generators in the system
1. The branch matrix: A list describing the properties of power lines and transformers (links) in the system
1. The area vector

For an explanation of these elements, see the [Matpower User Manual](http://www.pserc.cornell.edu/matpower/manual.pdf).

The output list contains two sublists.  The first of these contains data about the injections from the buses to the branches (power lines) in the system.  From this, the power flow magnitudes can be easily calculated from within Netlogo.  The second output sublist contains data about the output of the generators in the system. 

For further details about the contents of the input and output lists of the extension, we refer to the reader to the following demonstration model: https://github.com/ABollinger/MatpowerConnectDemonstrationModel  