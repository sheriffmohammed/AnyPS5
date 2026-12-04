# libc

## add Functional

- [alphasort](../../../core/libs/prx/libc/src/Directory.cpp) (libc) - an entry pointer or entry name that cannot be read throws `std::invalid_argument` instead of faulting the host, and so does a name with no terminator in its 256-byte array. The entry is copied out of guest memory once per comparison, so a sorted listing pays two entry copies per comparison in place of two unchecked name reads. The console's behaviour for those inputs is not measured. Closes when: compared with a console module.
