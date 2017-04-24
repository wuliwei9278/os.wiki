1. The system starts with startup.S and at line 72, it jumps (branches) to sysinit  

2. From sysinit,   
    - If Multicore is enabled, it will set up the necessary procedures for later use.  
    - Leave one core running, and put the rest of the cores to sleep.  
    - main() is triggered to start the kernel.  