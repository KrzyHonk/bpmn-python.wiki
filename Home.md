# Welcome to the bpmn-python wiki!

## Project description
This project is focused on creating a Python library, that allows to import/export BPMN diagram (as an XML file) and provides a simple visualization capabilities. In addition, this library provides methods to manually create a BPMN process using Python.

## Subpages


## Project structure
* bpmn_python - main module of project, includes all source code
* tests - unit tests for package
* examples - examples of XML files used in tests
* docs - documentation for package

## External libraries used in project
* [NetworkX](https://networkx.github.io/) - NetworkX is a Python language software package for the creation, manipulation, and study of the structure, dynamics, and functions of complex networks. We use this library to implement a graph representation of BPMN diagram,
* [Matplotlib](http://matplotlib.org/) - matplotlib is a python 2D plotting library. Used to provide simple visualization of BPMN diagram,
* [PyDotPlus](http://pydotplus.readthedocs.io/) - Python interface to Graphviz’s Dot language,
* [Graphviz](http://www.graphviz.org/) - Graphviz is open source graph visualization software. The Graphviz layout programs take descriptions of graphs in a simple text language, and make diagrams in useful formats.

## Project requirements
Project is targeted for Python 2.7. We use some built-in modules in our implementation (uuid, minidom, elementtree).
Make sure you have installed required external libraries:
* NetworkX,
* Matplotlib,
* PyDotPlus.

Also, make sure you have installed Graphviz on your computer and set up all required system enviroment variables. You can find instructions on Graphviz webpage.