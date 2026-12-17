# qirtoqasm: QIR to OpenQASM translator

[![Latest Version](https://img.shields.io/pypi/v/qirtoqasm.svg)](https://pypi.python.org/pypi/qirtoqasm)
[![Supported Python Versions](https://img.shields.io/pypi/pyversions/qirtoqasm.svg)](https://pypi.python.org/pypi/qirtoqasm)
[![Build status](https://github.com/amazon-braket/qirtoqasm/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/amazon-braket/qirtoqasm/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/amazon-braket/qirtoqasm/graph/badge.svg)](https://codecov.io/gh/amazon-braket/qirtoqasm)
[![Documentation Status](https://readthedocs.org/projects/qirtoqasm/badge/?version=latest)](https://qirtoqasm.readthedocs.io/en/latest/?badge=latest)

qirtoqasm translates [QIR](https://github.com/qir-alliance/qir-spec)
programs into [OpenQASM 3.0](https://openqasm.com) that you can run on
Amazon Braket. It handles both the
[Base Profile](https://github.com/qir-alliance/qir-spec/blob/main/specification/under_development/profiles/Base_Profile.md)
and the
[Adaptive Profile](https://github.com/qir-alliance/qir-spec/blob/main/specification/under_development/profiles/Adaptive_Profile.md).

Many quantum compilers write QIR as their output format, but Braket
takes OpenQASM 3. qirtoqasm sits between the two, so you can send a
program from any QIR-producing compiler to Braket without editing the
result by hand.

The translator is written in Rust and has no dependency on LLVM or a
Python runtime. You can call it from:

- Python, through the `qirtoqasm` package
- Rust, through the `qirtoqasm-core` crate
- C, through `libqirtoqasm` and `qirtoqasm/qirtoqasm.h`
- C++20, through `qirtoqasm/qirtoqasm.hpp`

Each interface has a single `translate` function. Options are passed
as keyword arguments (Python) or an options struct (Rust, C, C++), so
new options can be added later without breaking existing code.


## Output written for Braket

You can pass the output straight to `braket.ir.openqasm.Program`. To
make that work, qirtoqasm uses Braket's gate names instead of the ones
in OpenQASM's `stdgates.inc`:

| Gate | qirtoqasm emits | `stdgates.inc` name |
|---|---|---|
| CNOT | `cnot` | `cx` |
| Toffoli | `ccnot` | `ccx` |
| Ising XX / YY / ZZ | `xx` / `yy` / `zz` | `rxx` / `ryy` / `rzz` |

The output also has no `include "stdgates.inc";` line, and classical
registers are declared as plain `bit[N] c;` without the `output`
keyword.


## Installation

```bash
pip install qirtoqasm
```

You need Python 3.11 or later. The wheel includes everything it needs,
so you don't need Rust or LLVM installed. We publish wheels for:

- Linux: manylinux x86_64 and aarch64, musllinux x86_64
- macOS: x86_64 and arm64
- Windows: x86_64


## Python quick start

```python
import qirtoqasm

qasm = qirtoqasm.translate("""
    %Qubit = type opaque
    %Result = type opaque
    define void @main() #0 {
      call void @__quantum__qis__h__body(%Qubit* null)
      call void @__quantum__qis__cnot__body(%Qubit* null, %Qubit* inttoptr (i64 1 to %Qubit*))
      call void @__quantum__qis__mz__body(%Qubit* null, %Result* null)
      call void @__quantum__qis__mz__body(%Qubit* inttoptr (i64 1 to %Qubit*), %Result* inttoptr (i64 1 to %Result*))
      ret void
    }
    declare void @__quantum__qis__h__body(%Qubit*)
    declare void @__quantum__qis__cnot__body(%Qubit*, %Qubit*)
    declare void @__quantum__qis__mz__body(%Qubit*, %Result*) #1
    attributes #0 = { "entry_point" "qir_profiles"="base_profile" "requiredQubits"="2" "requiredResults"="2" }
    attributes #1 = { "irreversible" }
""")
print(qasm)
```

`translate` takes the QIR as a string. To translate a file, read it
first:

```python
from pathlib import Path

qasm = qirtoqasm.translate(Path("bell.ll").read_text())
```

The last line of every output is a `// generated-by:` comment that
records the qirtoqasm version and QIR profile. If you call qirtoqasm
from your own tool, you can add your tool's name to that comment with
the `producer` argument:

```python
qasm = qirtoqasm.translate(ir_text, producer="mylib 0.1.2")
# last line: // generated-by: {"name":"qirtoqasm","version":"…","profile":"base_profile","producer":"mylib 0.1.2"}
```

### Run on Amazon Braket

```python
from pathlib import Path

import qirtoqasm
from braket.devices import LocalSimulator
from braket.ir.openqasm import Program

program = Program(source=qirtoqasm.translate(Path("bell.ll").read_text()))
result = LocalSimulator().run(program, shots=1000).result()
print(result.measurement_counts)
```

### Input format

qirtoqasm reads LLVM text IR (`.ll` files). It doesn't read LLVM
bitcode (`.bc`). If you have bitcode, convert it with `llvm-dis`
first. We made this choice so that qirtoqasm doesn't have to link
against LLVM, which keeps the wheel small and the build hermetic.


## C++ quick start

You need a C++20 compiler.

```cpp
#include <qirtoqasm/qirtoqasm.hpp>

// Default options
std::string qasm = qirtoqasm::translate(qir_text);

// Custom options, using C++20 designated initializers
std::string qasm = qirtoqasm::translate(qir_text,
    qirtoqasm::Options{ .producer = "mylib 0.1.2" });

// Both throw qirtoqasm::TranslationError on failure.
```

To link it from CMake:

```cmake
find_package(qirtoqasm REQUIRED)
target_link_libraries(my_target PRIVATE qirtoqasm::qirtoqasm)
target_compile_features(my_target PRIVATE cxx_std_20)
```


## C quick start

```c
#include <qirtoqasm/qirtoqasm.h>

char *out = NULL, *err = NULL;

// Pass NULL to use the default options.
if (qirtoqasm_translate(qir_text, NULL, &out, &err) != QIRTOQASM_OK) { /* … */ }

// To set options, call qirtoqasm_options_init first. That way any
// fields added in later versions get their default values.
qirtoqasm_options_t opts;
qirtoqasm_options_init(&opts);
opts.producer = "mylib 0.1.2";
if (qirtoqasm_translate(qir_text, &opts, &out, &err) != QIRTOQASM_OK) { /* … */ }

qirtoqasm_free_string(out);
qirtoqasm_free_string(err);
```

The options struct stores its own version and size, so new fields can
be added without breaking existing callers.

To build the native library yourself, see
[DEVELOPMENT.md](DEVELOPMENT.md).


## What qirtoqasm supports

**Gates.** Any QIS gate named `__quantum__qis__<name>__body` for these
names: `h`, `x`, `y`, `z`, `s`, `t`, `cnot`/`cx`, `cy`, `cz`, `swap`,
`rx`, `ry`, `rz`, `ccx`/`ccnot`, `rxx`, `ryy`, `rzz`, `reset`,
`phasedx`, and measurement (`mz`, `m`, `mresetz`). Adjoints (`__adj`)
are supported for gates that aren't their own inverse.

**Mid-circuit measurement.** You can read a result with
`__quantum__qis__read_result__body` or `__quantum__rt__read_result`
and branch on it with `br i1`.

**Boolean conditions.** Conditions can combine results with:

- `icmp` on `i1` or `iN`, using any of the ten LLVM integer predicates
- `and`, `or`, and `xor` on `i1`, including `xor i1 %x, true` for NOT
- `select i1`, including the `select %c, %b, false` and
  `select %c, true, %b` forms that compilers use for `&&` and `||`
- `phi i1` merges from short-circuit evaluation

**Integer arithmetic.** `add`, `sub`, and `mul` on classical values
(the `nuw`, `nsw`, and `exact` flags are allowed). The operands must
be classical register reads, integer constants, or the result of
other arithmetic like this. qirtoqasm writes the expression out in
full wherever the value is used.

**Counters.** A common pattern counts measurement outcomes, for
example `if r == One { set count = count + 1; }`. In QIR this shows
up as a chain of `phi i32` or `phi i64` nodes. qirtoqasm turns the
chain into one OpenQASM `int` variable, with an `if` for each
increment and for any later threshold check (`if (cint_N >= T)`).

After LLVM optimization, the same pattern often appears as nested
`select i1 %c, iN A, iN B` instructions instead. qirtoqasm rewrites
each `select` as `(cond) * A + (1 - cond) * B`.

**Constant parameter arrays.** When a frontend stores rotation angles
in a local array (using `alloca`, `bitcast`, `getelementptr`, `store`,
and `load`), qirtoqasm replaces each read with its constant value.
For example, `rx(angles[0], q[0])` with `angles=[0.1, 0.2]` becomes
`rx(0.1) q[0];`.

**Multi-controlled gates.** Calls through the
`generalizedInvokeWithRotationsControlsTargets` intrinsic map to
Braket gates for these cases:

| Inner callee | Controls | Targets | Braket gate |
|---|---|---|---|
| `__quantum__qis__x__ctl` | 1 | 1 | `cnot` |
| `__quantum__qis__x__ctl` | 2 | 1 | `ccnot` |
| `y__ctl` | 1 | 1 | `cy` |
| `z__ctl` | 1 | 1 | `cz` |
| `swap__ctl` | 1 | 2 | `cswap` |
| `phaseshift__ctl` | 1 | 1 | `cphaseshift` |

If the adjoint flag is set, the gate gets an `inv @` modifier. Other
combinations raise an error that tells you to decompose the gate
before translation.

**Control flow.** Straight-line blocks, `if` and `if`/`else`, `while`
loops with a single exit and a single back edge, and short-circuit
`phi` merges.

**Types.** `%Qubit`, `%Result`, and struct literals passed by value,
such as `{ double*, i64 }`. Any other struct type raises
`QirToQasmError`.


## What qirtoqasm doesn't support

These raise `qirtoqasm.QirToQasmError`, and the message says what
caused the problem.

- **Complex control flow.** Irreducible control flow, loops with more
  than one entry, and nested loops that can't be turned into
  structured code.
- **Dynamic qubit allocation.** `__quantum__rt__qubit_allocate` isn't
  supported. Qubits must use fixed addresses through `inttoptr`.
- **`select` on floating-point values.** For example,
  `select i1 %c, double A, double B` to pick a rotation angle.
  OpenQASM 3 has no ternary operator, so split this into `if`/`else`
  branches or compute the value before translation. (`select` on
  integers is supported, as described above.)
- **`phi` nodes that carry a value around a loop.** For example, a
  counter or flag that updates on each pass through a loop. `phi`
  nodes after an `if` are fine.
- **Controlled gates not in the table above.** For example, X with
  three controls, or controlled H. Decompose these before translation,
  or [open an issue](https://github.com/amazon-braket/qirtoqasm/issues/new/choose)
  if you'd like us to add a mapping.


## Contributing and feedback

To report a bug, request a feature, or send us feedback,
[open an issue](https://github.com/amazon-braket/qirtoqasm/issues/new/choose).
Pull requests are welcome too. Before you start, open an issue that
describes what you plan to do, or comment on an existing one. See the
[contributing guidelines](CONTRIBUTING.md) for details.

If you have a question, ask in the Quantum Technologies section of
[AWS re:Post](https://repost.aws/topics/TAxin6L9GYR5a3NElq8AHIqQ/quantum-technologies).
Tag it "Amazon Braket" and put "qirtoqasm" in the title.


## Tests

```bash
tox -e unit-tests
```

For the full development setup (Rust, maturin, CMake, coverage, and
the other tox environments), see [DEVELOPMENT.md](DEVELOPMENT.md) and
the [documentation](https://qirtoqasm.readthedocs.io/).


## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for
how to report a security issue.


## License

This project is licensed under the Apache-2.0 License.
