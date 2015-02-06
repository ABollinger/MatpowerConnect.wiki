What is it?
MatpowerConnect is an extension for the agent-based modeling platform Netlogo.  It allows for runtime linkage between Netlogo and the power systems simulation package Matpower (http://www.pserc.cornell.edu//matpower/).

How does it work?
The MatpowerConnect extension consists of two key components.  The first of these is a set of Java classes, which (1) open a GNU Octave session, (2) translate the Netlogo inputs into a form understandable to GNU Octave, (3) pass these inputs to GNU Octave, (4) accept outputs from GNU Octave, (5) pass these back to Netlogo and (6) close the GNU Octave session.  The second key component is a MATLAB M-file which accepts inputs from the Java classes and and calls on Matpower to solve the power flow equations.  This M-file -- PowerFlowWrapper.m -- also adds an important layer of functionality to the MatpowerConnect extension by enabling the simultaneous processing of multiple networks.  Upon receiving an input from Netlogo, PowerFlowWrapper.m first identifies and separates the constituent networks and processes these sequentially using Matpower.  This means that multiple networks (or isolated components within a single network) can be effectively handled by the extension.  While the above-noted Java classes are compressed into a JAR file, PowerFlowWrapper.m is uncompressed and can easily be edited by any user familiar with the MATLAB language.  This allows users to modify and extend this code, and to take advantage of Matpower's advanced features, including AC power flow calculations and optimal power flow analysis.

How can I use it?
The MatpowerConnect Extension accepts as input a list.  This list contains all of the necessary information for Matpower to perform power flow calculations over a defined electricity network.  The list includes 5 elements, in the following order:
The BaseMVA
A list describing the properties of power lines and transformers (links) in the system (the branch matrix)
A list describing the properties of buses (nodes) in the system (the bus matrix)
A list describing the properties of generators in the system (the generator matrix)
The area
