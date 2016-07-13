Q: How do I resolve a `relocation truncated` error when running `makenek`

The following error was encountered when using compiling Nek with a new installation of the code:
```
obj/drive2.o: In function `plan3_vol_':
1612 drive2.f:(.text+0x32a9): relocation truncated to fit: R_X86_64_32 against symbol `scrns_' defined in COMMON section in obj/convect.o
1613 drive2.f:(.text+0x32c1): relocation truncated to fit: R_X86_64_32 against symbol `scrns_' defined in COMMON section in obj/convect.o
1614 drive2.f:(.text+0x32d5): relocation truncated to fit: R_X86_64_32 against symbol `scrns_' defined in COMMON section in obj/convect.o
1615 drive2.f:(.text+0x32e8): relocation truncated to fit: R_X86_64_32 against symbol `scrvh_' defined in COMMON section in obj/hsmg.o
1616 drive2.f:(.text+0x32ed): relocation truncated to fit: R_X86_64_32 against symbol `scrvh_' defined in COMMON section in obj/hsmg.o
1617 drive2.f:(.text+0x3300): relocation truncated to fit: R_X86_64_32 against symbol `scrns_' defined in COMMON section in obj/convect.o
1618 drive2.f:(.text+0x3306): relocation truncated to fit: R_X86_64_32 against symbol `scrns_' defined in COMMON section in obj/convect.o
1619 drive2.f:(.text+0x330b): relocation truncated to fit: R_X86_64_32 against symbol `scrns_' defined in COMMON section in obj/convect.o
1620 drive2.f:(.text+0x3331): relocation truncated to fit: R_X86_64_32S against symbol `scrvh_' defined in COMMON section in obj/hsmg.o
1621 drive2.f:(.text+0x3339): relocation truncated to fit: R_X86_64_32S against symbol `scrvh_' defined in COMMON section in obj/hsmg.o
1622 drive2.f:(.text+0x3360): additional relocation overflows omitted from the output
1623 collect2: ld returned 1 exit status
1624 make: *** [nek5000] Error 1
```

This error occurs due to Fortran 77 allowing static allocations only. This can be fixed by finding the following line in the makenek script,
```
# Fortran compiler
F77="mpif77"
```

And adding `-mcmodel=medium` inside the quotes, e.g.:
```
# Fortran compiler
F77="mpif77 -mcmodel=medium"
```

Then using the command `makenek clean` and trying to recompiling.

Reference:
1. https://software.intel.com/en-us/node/579558