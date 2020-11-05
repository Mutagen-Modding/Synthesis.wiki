# Could not load file or assembly
Could not load file or assembly `Mutagen.Bethesda.Synthesis`

This sometimes is caused by a mismatch between 32-bit and 64-bit DotNet SDK installations.

If you have both 32 and 64 bit SDKs installed, it is recommended to uninstall all DotNet SDKs, and install only 64-bit.

Additionally, some PATH variables might remain incorrect afterwards.  If you cannot run in a command line: `dotnet --version` and get a proper response afterwards, this is a good indication.  Find your PATH variables and make sure it only points to the x64 install path.

