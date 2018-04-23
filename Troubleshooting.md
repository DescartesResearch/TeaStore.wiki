The TeaStore may not run as expected or some issues may pop up. This page collects common issues, especially regarding issues caused by JVM or OS configurations.

## Tomcat (re-)starts extremely slowly

Tomcat may start extremely slowly. To improve startup times, set the security provider to urandom. Specifically, edit the _java.security_ file of your JRE (eg. in _/etc/java-8-oracle/security/java.security_) find the line:

    securerandom.source=file:/dev/random

and change it to

    securerandom.source=file:/dev/urandom

## TeaStore starts failing after a certain time

High loads may cause the TeaStore to fail after a certain time and then recover later (usually 1 minute after the load started). This issue should have been fixed in newer versions of the TeaStore. Please submit a bug report if it reappears in any version starting with 1.0.1 or later.

This is due to HTTP connections running out and the TeaStore not being able to send/receive data to/from services. A quick fix to this problem is to set the following options on all hosts:

    $ echo 30 > /proc/sys/net/ipv4/tcp_fin_timeout
    $ echo 1 > /proc/sys/net/ipv4/tcp_tw_recycle
    $ echo 1 > /proc/sys/net/ipv4/tcp_tw_reuse

Note that this quick fix is not permanent and gets lost after reboot. It must be configured in the corresponding files for permanency. In addition, some newer kernels (4.12 and above?) may not support this fix.