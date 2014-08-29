This is a list of potential work items that relate to the SELinux kernel component.  If you are interested in helping out with one of these items, or have something you would like to add, please contact the SELinux development team using the mailing list below.

[SELinux Developer's Mailing List Subscription Page](https://www.nsa.gov/research/selinux/list.shtml)<br/>
[SELinux Developer's Mailing List Archive](http://marc.info/?l=selinux)

At the moment most of the work items have been taken from an older SELinux todo list which was not well maintained, and as a result many of the items are no longer applicable.  We will be going through this older list to capture items that are still relevant, moving them to the "New Items" list below, but this will likely take some time.

##New Items
* item #N1
* item #N2

##Carryover Items from the Old Todo List
* Fix error propagation for policydb_read to reflect actual errors rather than the default of -EINVAL.
* Reduce SELinux memory footprint, both static and dynamic.
* Improve scripts/selinux/mdp to generate a more useful minimal policy as a starting point. Also make it more flexible.
* Dynamic discovery of initial SIDs, similar to dynamic discovery of classes/perms. Map kernel initial SIDs to policy initial SIDs by string name rather than requiring identical index values, handle unknown initial SIDs cleanly (map to unlabeled), and allow future extensibility without causing problems (start regular SIDs at some fixed offset, e.g. 100, or start from the highest legal value and decrement, so that policy reload that changes the number of initial SIDs won't affect them).
* Distinguish access(2) from open(2) auditing (see https://bugzilla.redhat.com/show_bug.cgi?id=495211).
* Audit hooks to ensure that we don't have any more cases where DAC can be weakened.
* Fix the performance issue apparently related to syscall audit which Linus keeps whining about.
* Add support for SCTP (see https://bugzilla.redhat.com/show_bug.cgi?id=517676).
* Fix signal inheritance controls (possibly drop some or all, or only enforce in policy for certain domains).
* UBIFS support.
* Add LTP tests for recent kernel changes.
* Eliminate the need for secondary_ops altogether by providing LSM support for reverting to the original (capability) security module.
* Reduce size of critical sections and use of GFP_ATOMIC.
* Investigate security policy for cgroups.
* Add a 'map' check on mmap and mprotect so that we can distinguish memory mapped access (since it has different implications for revocation).
* Add support for CRFS (Coherent Remote File System). (?)
* Automate checking for new syscalls in kernels (-mm, -rc etc).
* Fine-grained labeling for USBFS and other pseudo filesystems of interest.
* NFSv4 support (in progress).
* Revoke memory-mapped file access upon policy change or setxattr.
* Real device labeling and access control (i.e. bind a label to a device in the kernel irrespective of what device node is used to access it so that a process that can create any device nodes at all can't effectively bypass all device access controls just by creating an arbitrary node to any device in a type accessible to it).
* Full APIs for getting and setting security contexts of sockets and IPC objects. Ensure that socket context is kept consistent on socket inode and sock structures when changed.
* Polyinstantiated ports based on security label.
* Increased granularity for Generic Netlink.
* CIFS support for single-context clients (also has xattrs & Karl says it's better than NFS).
* Crypto policy for domains & object handling.
* Expand LTP as a full regression testuite for every permission & class.
* Update performance testing & profiling, try to characterize SELinux performance overhead and identify performance hotspots for improvement.
* Better controls for posix message queues. (?)
* Move *mem permissions to a new memprotect class. May require a bump in the policy version.
* Better support for FS whose labelling behaviour is not specified in policy. If nothing from policy just test for xattr support and use it if it is there (in progress at RH, patch reverted due to fuse deadlocks). 
* Kernel memory leak detector flags SELinux on policy reload. This may be due to {new,old}policydb being on the stack and memcpy'd into the data section policydb (aka probably false positive).
* Better validation of classes/perms on policy reload. Warn if any permissions are defined in a kernel class in the policy that are not defined in the kernel's classmap.