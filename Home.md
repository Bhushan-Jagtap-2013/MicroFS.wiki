Welcome to the MicroFS wiki!
### Features : 
1. Page size file system




***

# Links for Reference
### Kernel development
* [Debugging methods](https://kernelnewbies.org/KernelHacking-HOWTO/Debugging_Kernel)
* [Kdump-configuration](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Kernel_Crash_Dump_Guide/sect-kdump-config-gui.html)

### Github
* [How to use github for collaboration](https://www.youtube.com/watch?v=SCZF6I-Rc4I)
* [Rebase github to correct commit logs](http://stackoverflow.com/questions/495345/how-to-remove-selected-commit-log-entries-from-a-git-repository-while-keeping-th)
* [Working with the branches for collaboration](https://www.youtube.com/watch?v=zfx1F6X77G4)

>  $ git branch NewBranchName # To create a branch

>  $ git branch # Display all branches

>  $ git checkout NewBranchName # switch to new branch

>  $ git push origin NewBranchName # push the branch to github

>  $ git checkout OldBranchName

>  $ git merge NewBranchName # merge new with old

>  $ git branch -d NewBranchName # delete old branch



### Task 1 : Create simple module and register/unregister FS

* [Device driver and kernel module](http://www.tldp.org/LDP/lkmpg/2.6/html/lkmpg.html#AEN121)
* [Registering the File Systems](http://www.science.unitn.it/~fiorella/guidelinux/tlk/node105.html)


### Task 2 : Mounting a file system
* [Mounting a file system](http://www.science.unitn.it/~fiorella/guidelinux/tlk/node106.html#SECTION001124000000000000000)
* [Super block operations explanation] (http://www.makelinux.net/books/lkd2/ch12lev1sec5)
* [container_of] (http://radek.io/2012/11/10/magical-container_of-macro/)

### Task 3 : Implement Directory lookup to support 'ls' command
* [ls command explained with systemtap](https://gist.github.com/amitsaha/8169242)