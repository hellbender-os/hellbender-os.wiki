Memory protection domains:
 * Kernel running in ring0.
    + Permanently mapped at a fixed virtual address.
 * Services running as "trusted user space" in ring3.
    + Address space protected from other services and applications.
    + Address space "activated" by gated "[[Inter Domain Calls|IDC]]".
    + Core services assigned a fixed virtual address.
    + Other services dynamically loaded and relocated.
 * Applications running in ring3.
    + All applications mapped at the same fixed virtual address.

Kernel contains:
 * Everything requiring ring0.
 * Everything required to initialize core services.
 * Anything required for the above features to work.

Core services contain:
 * Everything required by the standard C libraries.
 * Everything required to run init-process from ramdisk.
 * Anything required for the above features to work.
