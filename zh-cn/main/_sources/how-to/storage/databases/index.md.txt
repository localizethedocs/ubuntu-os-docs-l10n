---
myst:
  html_meta:
    description: Introduction to database systems on Ubuntu comparing MySQL and PostgreSQL features, use cases, and configuration options.
---

```{tags}
Index,
Storage
```

(databases)=
# Databases

Ubuntu provides two popular database servers. They are
[MySQL](https://www.mysql.com/) and [PostgreSQL](https://www.postgresql.org/).

Both are popular choices among developers, with similar feature sets and performance capabilities. Historically, PostgreSQL tended to be a preferred choice for its attention to standards conformance, features, and extensibility, whereas MySQL may be more preferred for higher performance requirements. However, over time each has made good strides catching up with the other. Specialised needs may make one a better option for a certain application, but in general both are good, strong options.

They are available in the Main repository and equally supported by Ubuntu. In
our {ref}`how-to section <how-to>` we have guides that explain how to install
and configure these database servers.

* {ref}`How to install and configure MySQL <install-mysql>`
* {ref}`How to install and configure PostgreSQL <install-postgresql>`

:::{toctree}
:hidden:
:titlesonly:

install-mysql
install-postgresql
:::
