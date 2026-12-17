```{tags}
Index
```

# High Availability on Ubuntu

Review the Pacemaker resource and fence agents, as well as the command mappings between alternative solutions.

:::{note}
In Ubuntu 23.04 (Lunar) and onward, `pcs` became the recommended and supported tool for managing Pacemaker clusters. The 23.04 release is the last release where `crmsh` is available.
:::

:::{toctree}
:titlesonly:

pacemaker-resource-agents
pacemaker-fence-agents
migration-from-crmsh-to-pcs
:::
