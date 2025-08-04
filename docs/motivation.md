# Motivation

The `linalg` dialect in MLIR provides a powerful, high-level abstraction for linear algebra operations. It allows developers to write code that is both expressive and easy to understand. However, for maximum performance, it's often necessary to lower these operations to a low-level representation like TVM TIR.

This is where the Linalg-TVM TIR Bridge comes in. It provides a simple, easy-to-use API for compiling `linalg` operations to high-performance TVM TIR code. This allows developers to take advantage of the high-level abstractions of `linalg` without sacrificing the performance of TVM.

## Why not just use `linalg` on its own?

While `linalg` is a powerful tool, it is not a complete solution. It is designed to be a part of a larger ecosystem of tools, and it relies on other tools to provide the low-level code generation and optimization capabilities that are necessary for high-performance computing.

## Why not just use TVM on its own?

TVM is a powerful tool for optimizing and compiling deep learning models, but it is not a general-purpose programming language. It is designed to be used in conjunction with other tools, and it relies on other tools to provide the high-level abstractions that are necessary for productive programming.

## The Best of Both Worlds

The Linalg-TVM TIR Bridge provides the best of both worlds. It allows developers to write high-level, expressive code in `linalg`, and it provides the low-level code generation and optimization capabilities of TVM. This allows developers to write code that is both easy to understand and highly performant.
