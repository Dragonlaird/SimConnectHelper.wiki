What is this?

As many developers have discovered, connecting to Microsoft Flight Simulation 2020 (MSFS 2020) using code requires the use of the MSFS 2020 SimConnect SDK.

This is a DLL, written in C++ and can be quite daunting. Especially since there is very little documentation available for it.

The SDK also provides a wrapper, to use the DLL within managed code (e.g. C#), which provides all the same methods etc, still not much documentation relating to this.

As part of a tutorial in the MSFS 2020 Forum, I have developed this code with 2 aims in mind.

To de-mystify some of the SimConnect features
To simplify its use by providing an optional replacement SDK