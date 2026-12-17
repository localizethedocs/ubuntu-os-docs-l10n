---
myst:
  html_meta:
    description: Join Ubuntu Server to Microsoft Active Directory domains and forests using Winbind with rid or autorid backends.
---

```{tags}
Index,
Windows
```

(active-directory-integration)=
# Active Directory integration

If you have a Microsoft Active Directory domain set up, you can join your Ubuntu Server to it. There are a number of choices you need to make about your setup before you can begin, so you may want to refer to the Configuration section first.


## Introduction

New to Active Directory integration? Start with an overview of the concepts and terminology.

## Configuration

This section will talk you through the options available and help you make the appropriate choices for your setup.

## Integration

If you have a Microsoft Active Directory domain set up, you can join your Ubuntu Server to it. There are a number of choices you need to make about your setup before you can begin, so you may want to refer to our {ref}`AD integration explanations <explanation-active-directory-integration>` first.

:::{toctree}
:titlesonly:

Prepare to join a domain <join-a-domain-with-winbind-preparation>
Join a simple domain with the rid backend <join-a-simple-domain-with-the-rid-backend>
Join a forest with the rid backend <join-a-forest-with-the-rid-backend>
Join a forest with the autorid backend <join-a-forest-with-the-autorid-backend>
:::
