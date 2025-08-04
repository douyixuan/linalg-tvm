# Getting Started

This guide will walk you through the process of using the Linalg-TVM TIR Bridge to compile your first `linalg` operation.

## Prerequisites

Before you begin, you will need to have the following installed:

- TVM
- MLIR

## Installation

To install the Linalg-TVM TIR Bridge, you can use pip:

```bash
pip install linalg-tvm-bridge
```

## Your First Compilation

Now you're ready to compile your first `linalg` operation. Here's an example of how to compile a simple `mat-mul` operation:

```python
import linalg
import tvm

# 1. Define your linalg operation
@linalg.generic
def matmul(A: linalg.Tensor, B: linalg.Tensor) -> linalg.Tensor:
    return linalg.matmul(A, B)

# 2. Compile the operation to TVM TIR
tir_module = linalg.to_tir(matmul)

# 3. Build the TVM module
target = tvm.target.Target("llvm")
mod = tvm.build(tir_module, target=target)

# 4. Run the compiled function
a = tvm.nd.array(...)
b = tvm.nd.array(...)
c = tvm.nd.array(...)
mod(a, b, c)
```
This is a simplified example, but it demonstrates the basic workflow of using the Linalg-TVM TIR Bridge. For more advanced usage, please refer to the rest of our documentation.
