---
myst:
  html_meta:
    description: Understanding Device Mapper Multipathing for aggregating I/O paths between server nodes and storage arrays on Ubuntu Server.
---

```{tags}
Index,
Storage
```

(explanation-multipath)=
# Multipath

Device Mapper Multipathing (which we call "Multipath") allows you to create a single virtual device to aggregate different input/output (I/O) paths between server nodes and storage arrays.

## Introduction

* {ref}`Introduction to Device mapper multipathing <introduction-to-multipath>`

## Configuration

* {ref}`Configuration options and overview <configuring-multipath>`
* {ref}`Configuration examples <multipath-configuration-examples>`
* {ref}`Common tasks and procedures <common-multipath-tasks-and-procedures>`


:::{toctree}
:hidden:
:titlesonly:

intro-to-multipath
configuring-multipath
multipath-configuration-examples
common-multipath-tasks-and-procedures
:::
