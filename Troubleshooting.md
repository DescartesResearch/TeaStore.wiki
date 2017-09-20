The Pet Supply Store may not run as expected or some issues may pop up. This page collects common issues, especially regarding issues caused by JVM or OS configurations.

## Tomcat (re-)starts extremely slowly

## Pet Supply Store starts failing after a certain time (usually 1 minute)

This is due to HTTP connections running out and the pet supply store not being able to send/receive data to/from services. A quick fix to this problem is to set the following options on all hosts:

    $ echo 30 > /proc/sys/net/ipv4/tcp_fin_timeout
    $ echo 1 > /proc/sys/net/ipv4/tcp_tw_recycle
    $ echo 1 > /proc/sys/net/ipv4/tcp_tw_reuse

Note that this quick fix is not permanent and gets lost after rebbot. It must be configured in the corresponding files for permanency. In addition some newer kernels (4.12 and above?) may not support this.