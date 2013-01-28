MemGuard is a memory bandwidth reservation system for multi-core platforms. It allows each core to reserve a fraction of memory bandwidth that can be guaranteed without worrying about interference from memory accesses on other cores. The detail of the system can be found at [here](https://wiki.engr.illinois.edu/download/attachments/175669298/memguard-rtas13.pdf?version=1&modificationDate=1358575413000).

Basic installation and usage are provided in the following.

Installation
============
    Compile the kernel with CONFIG_SCHED_EVENT_THROTTLE=y enabled.
    After boot with the new kernel, compile the memsched kernel module as follows. 
    # cd kernel/sched/memsched
    # make
    Load the module by doing
    # insmod memsched.ko

Usage
============
    Once it is loaded, it provides several configuration interfaces as follows:

    - per-core bandwidth assignment.

      assign 900,100,100,100 MB/s for Core 0,1,2,3
      # echo mb 900 100 100 100 > /sys/kernel/debug/memsched/limit

      assign 70%,10%,10%,10% of guaranteed bandwidth(r_min) for Core 0,1,2,3
      # echo 70 10 10 10 > /sys/kernel/debug/memsched/limit

      assign weights(1:2:4:8) for Core 0,1,2,3
      # echo 1 2 4 8 > /sys/kernel/debug/memsched/share

    - per-task mode (use task priority as core's memory weight)

      enable per-task mode
      # echo taskprio 1 > /sys/kernel/debug/memsched/control

      disble per-task mode (=per-core mode)
      # echo taskprio 0 > /sys/kernel/debug/memsched/control

    - set maxbw (r_min in the paper)

      # echo maxbw 1200 > /sys/kernel/debug/memesched/control

    - reclaim control

      enable
      # echo reclaim 1 > /sys/kernel/debug/memesched/control

      disable
      # echo reclaim 0 > /sys/kernel/debug/memesched/control

    - exclusive mode control

      spare b/w sharing mode in the paper
      # echo exclusive 2 > /sys/kernel/debug/memsched/control

      last exclusive. last core exclusively use the rest b/w (not in the paper)
      # echo exclusive 1 > /sys/kernel/debug/memsched/control

Paper
============
*  Heechul Yun, Yao Gang, Rodolfo Pellizzoni, Marco Caccamo, and Lui Sha. "MemGuard: Memory Bandwidth Reservation System for Efficient Performance Isolation in Multi-core Platforms", _Real-Time and Embedded Technology and Applications Symposium (RTAS)_. 2013 (to appear)|[pdf](http://web.engr.illinois.edu/~heechul/memguard-rtas13.pdf)