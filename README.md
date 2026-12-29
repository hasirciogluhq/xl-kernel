# xl-kernel

A library of kernel utilities for xlang. It holds what a Windows kernel driver needs, so that writing one takes less time.

The goal is to give xlang drivers every function of `ntoskrnl.exe` and of the other kernel modules, with the types and
constants they use, and without extra function call overhead. A driver can still bring functions of its own, or find them
through an export table or with a pattern search.

It is for Windows only for now. Other systems may follow.

## Status

The project has just started: the package has one function, `helloWorld`, which returns a text. The kernel functions
come next.

## Use

```
from "github.com/hasirciogluhq/xl-kernel" import helloWorld

local text = helloWorld()
```

## Contributing

Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache License 2.0](LICENSE)
