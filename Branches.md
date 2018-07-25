Switchtec-kernel repository hosts many branches. Based on the use of the branches, they can be divided into three groups.
* master branch
* backport branches
* topic branches
* release branches

### Master branch
The code in master branch is up to date and passed basic test. Master branch always tries to be compatible with 'latest' kernel. Currently, master branch code is compatible with kernel v4.17. 
* master

### Backport branches
To work with many other kernel versions, we also maintained a handful of backport branches. These branches have the same features as master branch. For a feature change, it's first merged into master, and then be merged from master into backport branches. Except kernel APIs, the code of backport branches are same as master's. These branches exist with infinite lifetime. 
* backport_3.10_to_4.3
* backport_4.4_to_4.7
* backport_4.8_to_4.11
* backport_4.12
* backport_4.13_to_4.14

### Topic branches (aka feature branches)
When a specific change is to be added, it first goes into a topic branch. There may be multiple topic branches. A topic branch exists as long as the topic is in development. A topic branch will eventually be merged back into master or discarded. 

### Release branches
Release branches support preparation of a product release. A release branch may look like release_kverX_to_kverY, which means code in this branch is compatible with kernel from kernel version X to kernel version Y. 
* release_kverX_to_kverY