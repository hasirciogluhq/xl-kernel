# xl-kernel

What a Windows kernel driver written in xlang needs, in one package.

The goal is to give xlang drivers every function of `ntoskrnl.exe` and of the other kernel modules (`hal.dll`,
`fltmgr.sys` and so on), with the types and constants they use, so that a driver author does not declare them by hand
and gets to the driver itself sooner.

A driver is not limited to what the package has. It can declare functions of its own, or find them at run time through
the export table of a module or with a pattern search.

## Status

The project has just started. The package has one function, `helloWorld`, which prints a line to the kernel debugger.
The rest is planned:

- the functions of `ntoskrnl.exe`, then those of the other kernel modules
- the structures, constants and status codes they use
- helpers to find a function by export name or by pattern

## Example

```
from "github.com/hasirciogluhq/xl-kernel" import helloWorld

@entry fn driverEntry(driver: *void, registryPath: *void) -> i32 {
    helloWorld()
    return 0
}
```

Build it as a driver:

```sh
xl build driver.xl --emit=driver --target x86_64-pc-windows-msvc -o driver.sys
```

This driver sets no unload routine, so Windows keeps it loaded until a restart. Windows loads only signed drivers; a test
machine takes a test signature after `bcdedit /set testsigning on` and a restart.
