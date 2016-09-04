# Accessing physical memory in Python


This is pure Python implementation of accessing /sys/bus/pci. it does not call libdevmem (the C library) - but does use standard Python library modules: mmap, ctypes and others.

Similarly you can access /dev/mem instead of PCI.



