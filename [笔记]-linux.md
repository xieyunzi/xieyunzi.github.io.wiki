### get glibc version

    $ getconf GNU_LIBC_VERSION
    glibc 2.27

### [file system mount info](https://unix.stackexchange.com/questions/149660/mount-info-for-current-directory)

    $ findmnt -T /
    TARGET SOURCE                       FSTYPE OPTIONS
    /      /dev/mapper/vagrant--vg-root ext4   rw,relatime,errors=remount-ro,data=ordered

### [get mounted file systems](https://unix.stackexchange.com/questions/24182/how-to-get-the-complete-and-exact-list-of-mounted-filesystems-in-linux)

    $ cat /proc/mounts
    sysfs /sys sysfs rw,nosuid,nodev,noexec,relatime 0 0
    proc /proc proc rw,nosuid,nodev,noexec,relatime 0 0

### get dynamic linked libraries

```
ldd <executable file>
# or
strace <command> 2>&1 | grep openat
# strace ls 2>&1 | grep openat
# https://askubuntu.com/questions/625224/how-to-redirect-stderr-to-a-file
```

### Basic form of shell:

    while (read command) {
      parse command
      execute command
    }

### What is a shell?

- The user interface to the operating system
- Functionality:
  - Execute other programs
  - Manage files
  - Manage processes
- A program like any other
- Executed when you log on