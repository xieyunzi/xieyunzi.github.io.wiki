### get glibc version

    $ getconf GNU_LIBC_VERSION
    glibc 2.27

### [file system mount info](https://unix.stackexchange.com/questions/149660/mount-info-for-current-directory)

    $ findmnt -T /
    TARGET SOURCE                       FSTYPE OPTIONS
    /      /dev/mapper/vagrant--vg-root ext4   rw,relatime,errors=remount-ro,data=ordered
