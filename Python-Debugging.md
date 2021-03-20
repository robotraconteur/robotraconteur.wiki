Several options are provided for debugging Python programs with Robot Raconteur. They include the following:

## Recommended Debuggers

It is recommended that either the Visual Studio Code or Eclipse PyDev debuggers be used for debugging Python Robot Raconteur applications.

## Visual Studio Code Quick Setup

Use the following debug configuration in `launch.json`:

```
{
    "name": "Python: Current File",
    "type": "python",
    "request": "launch",
    "program": "${file}",
    "console": "integratedTerminal",
    "env": {
        "ROBOTRACONTEUR_PYTHON_TRACEBACK_PRINT_EXC": "1",
        "ROBOTRACONTEUR_PYTHON_ENABLE_DEBUGPY": "TRUE",
        "ROBOTRACONTEUR_LOG_LEVEL": "DEBUG"
    }
}
```

The standard Python vscode extension produced by Microsoft must be installed for debugging. The impatient can skip the rest of this page and use the settings above.

## Standard Logging

Robot Raconteur provides logging functionality to help trace errors. See https://github.com/robotraconteur/robotraconteur/wiki/Logging for more information on the logging system.

Typical usage is to set the log level to `DEBUG` by setting the environmental variable `ROBOTRACONTEUR_LOG_LEVEL=DEBUG` or adding the command line option `--robotraconteur-log-level=DEBUG`.

On Linux and Mac OSX, use the following command to set the environmental variable:

    export ROBOTRACONTEUR_LOG_LEVEL=DEBUG

on Windows, use the following command:

    set ROBOTRACONTEUR_LOG_LEVEL=DEBUG

An example of setting this variable is shown in the above quick start section. See the Visual Studio Code and PyDev documentation for more details on setting environmental variables.

If environmental variables and command line options are not available, the log level can be configured using the API:

    RRN.SetLogLevelFromString('DEBUG')

## Python Debugging of Native Threads

Robot Raconteur uses a native thread pool to execute handlers and other callbacks. The VS Code and Eclipse PyDev debuggers require debugging of these native threads to be explicitly activated on each thread. Otherwise, the debuggers will not be able to interact with the native threads. Native thread debugging can be enabled for the Robot Raconteur thread pool using environmental variables. For VS Code, set `ROBOTRACONTEUR_PYTHON_ENABLE_DEBUGPY` to `TRUE`. An example of setting this variable is shown in the above quick start section. For Eclipse PyDev, set `ROBOTRACONTEUR_PYTHON_ENABLE_PYDEV` to `TRUE`. The environmental variables can be set in the launch configuration.

## Python Tracebacks

Robot Raconteur calls into Python to execute handlers and callbacks. If a Python exception is thrown, it is converted to a C++ exception and passed back to the caller. This provides an error message, but not a stack trace, and it can be passed to the peer node making it difficult to trace. Python tracebacks can be enabled, so that the node will immediately print out an error message and stack trace when an exception is caught. The stack trace printing can be enabled using either environmental variables or the API.

On Linux and Mac OSX, use the following command to set the environmental variable to enable :

    export ROBOTRACONTEUR_PYTHON_TRACEBACK_PRINT_EXC=TRUE

on Windows, use the following command:

    set ROBOTRACONTEUR_PYTHON_TRACEBACK_PRINT_EXC=TRUE

An example of setting this variable is shown in the above quick start section. See the Visual Studio Code and PyDev documentation for more details on setting environmental variables.

If environmental variables and command line options are not available, stack trace printing can be enabled using the API:

    RR.SetPythonTracebackPrintExc(True)





