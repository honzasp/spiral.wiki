After you successfully [[installed|Installation]] Spiral, you will find the
executable in `target/debug/spiral` (or `target/release/spiral`). You should
have also received your copy of the standard library in the directory `stdlib/`.
Spiral programs also need to be linked with the runtime library, so make sure
there is the static library `rt/build/runtime_debug.a` or
`rt/build/runtime_fast.a`.

To compile a Spiral program, you will need to tell the compiler the path to the
source file, a path where to find another Spiral modules (most notably the
standard library) and a path to a runtime library. (These paths could have
,,reasonable defaults'', but I believe that these implicit dependencies are the
root of all evil.)

When Spiral looks for modules, it walks through a list of directories. To add a
directory to this list, use `-I <dir>` (or `--include <dir>`), so you need to
pass `-I stdlib/` to let the program access the standard library. If you build
your own set of modules, you can add more directories to this list simply by
repeating the flag multiple time. The path to the runtime library is specified
with `-t <file>` (or `--runtime <file>`).

The compilation of a Spiral program is layered into multiple stages. By default,
the compiler runs all the steps to obtain the executable, but you can pass the
`-e` (or `--emit`) flag to make it output one of the intermediate forms (see
`--help` for details). The output file is by default located alongside the input
file with the extension determined by the requested type of output (no extension
of executables). You can override the output file with `-o <file>` (or `--output
<file>`).

To sum it up, you want to compile Spiral programs as:

    ./target/debug/spiral -I stdlib -r rt/build/runtime_debug.a your_program.spiral

(possibly with `-o your_executable_with_funny_name`).

You can find the concise usage and reveal some secret flags by passing `--help`
to the executable.
