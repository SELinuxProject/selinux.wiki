This is a list of potential work items that relate to the SELinux userspace components. If you are interested in helping out with one of these items, or have something you would like to add, please contact the SELinux development team using the mailing list below.

[SELinux Developer's Mailing List Subscription Page](https://www.nsa.gov/research/selinux/list.shtml)<br/>
[SELinux Developer's Mailing List Archive](http://marc.info/?l=selinux)

* libselinux: Rework context translation support to avoid overhead in the common case where mcstransd is not installed/active by default.

* libselinux:  Deprecate and eliminate legacy interfaces and compatibility code.  Update all legacy users to newer interfaces, e.g. matchpatchcon -> selabel_lookup, security_compute_av -> selinux_check_access, etc.

* libselinux:  Generalize policy pathname definitions and code so that it works cleanly on either Linux distributions or Android. 

* libsemanage:  Avoid module re-link on changes to other policy components.

* libsepol: Provide traceback to the original source allow rule on neverallow failures.

* libselinux: Flush and reload discover_class_cache on policy reload.

* libsepol:  Fix the port modify logic to support modifying ports in base policy.

* libselinux: Write missing man pages

``` {.wiki}
security_canonicalize_context
security_set_boolean_list
selinux_check_passwd_access
selinux_customizable_types_path
selinux_get_callback
selinux_init_load_policy
selinux_mkload_policy
selinux_raw_to_trans_context
selinux_trans_to_raw_context
selinux_translations_path
selinux_users_path
```