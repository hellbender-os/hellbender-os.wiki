Welcome to the hellbender-os wiki!

* [[Design Philosophy|design-philosophy]].
* Kernel.
    + Virtual memory management.
    + Physical memory management.
    + Processes / threads.
    + Scheduling.
    + Interrupt routing.
    + Boot process.
* Core Services.
    + Real-time clock.
    + Virtual file system.
    + InitRD file system.
    + Device file system.
    + ELF loading.
    + PS2 keyboard driver.
    + VGA text mode.
    + Virtual TTYs.
    + Magic keys.
    + Named semaphores.
* User space.
    + Init process.
    + Hellbender interactive shell (HellISh).
* Library support (just few of the functions here and there).
    + stdio.h
    + stdlib.h
    + dirent.h
    + fcntl.h
    + float.h
    + inttypes.h
    + limits.h
    + locale.h
    + math.h
    + pthread.h
    + sched.h
    + semaphore.h
    + signal.h
    + spawn.h
    + stddef.h
    + stdint.h
    + stdio.h
    + stdlib.h
    + string.h
    + time.h
    + unistd.h
    + sys/stat.h
    + sys/types.h
    + sys/wait.h
* System calls.
    + current_exec_path
    + exit
    + get_environment
    + make_executable
    + make_readonly
    + notify
    + print
    + set_program_break
    + spawn
    + wait_eq
    + wait_neq
    + yield
* Inter process communication.
    + Inter domain calls.
    + Semaphores.
    + Mutexes.
    + Condition variables.
* [[Tool chain|tool-chain]].
    + bintools-2.25
    + gcc-4.9.2
