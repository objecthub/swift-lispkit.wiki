<img src="https://github.com/objecthub/swift-lispkit/wiki/images/lispkit_logo_small.png" alt="LispKit" width="80" height="80" align="middle" />&nbsp;Swift LispKit
======================================================

## Overview

Welcome to the LispKit Wiki. This wiki is work in progress. It provides information on the architecture of the system as well as the supported Lisp-based language.

## Architecture

_LispKit_ is a macOS framework supporting functionality for parsing, compiling, and executing Scheme expressions. _LispKit_ is written fully in the programming language [Swift](http://www.swift.org).

1. Parser
2. Representation of expressions
3. Compilation to bytecode
4. [Virtual Machine](Virtual Machine)
5. [Bytecode instructions](Instructions)

## LispKit Language

The language supported by _LispKit_ is based on the R7RS standard of Scheme. It provides all standard R7RS libraries, comes with a range of SRFI libraries, and defines a small number of [LispKit-specific libraries](Libraries).