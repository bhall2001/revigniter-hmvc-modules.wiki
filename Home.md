Welcome to the revigniter-hmvc-modules wiki!

This page updated on progress.

Supported HMVC Methods (to date)

```
/module -- must have controller named same as module
/module/handler -- must have controller named same as module
/module/controller
/module/controller/handler
```

* controllers
* helpers
* libraries (next up)
* models
* views

***
**2015-NOV-24**

Added in support for Module Helper files. Logic checks module helper first then follows revIgniter standard logic to locate Helper.

**2015-Nov-19**

Added in initial support for HMVC Models.
Added the sample Chat server from docs as an example for Models.
Added in initial support for HMVC Controllers.

**2015-Nov-17**

Views should be working. It's only a first step but proves that HMVC for revIgniter is possible!

Lots of debug code = slower than normal performance. This will be removed eventually.