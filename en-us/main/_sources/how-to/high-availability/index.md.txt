---
myst:
  html_meta:
    description: Understanding High Availability concepts including redundancy, failover, load balancing, and DRBD for minimal downtime in Ubuntu Server.
---

```{tags}
Index,
Server,
High Availability
```

(high-availability)=
# High Availability on Ubuntu

High Availability is a way to ensure minimal downtime if and when system failures occur by using redundancy, failover and load balancing to keep services running.

## DRBD

Distributed Replicated Block Device (DRBD) mirrors block devices between multiple hosts. This guide shows how to install and configure a DRBD.

:::{toctree}
:titlesonly:

Install a Distributed Replicated Block Device (DRBD) <install-drbd>
:::
