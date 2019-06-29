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

### ltrace

ltrace 没有明确信息说明一个函数来自哪个库，这个信息需要借助 ldd 和 objdump 的辅助

- ldd 一个动态链接的应用使用了哪些库
- objdump 用于在每个库中找到给定的函数

```
vagrant@vagrant/06-29/15:34:18/~ ltrace -c cat /dev/null 2>&1 | grep fileno
  5.48    0.000086          43         2 fileno

vagrant@vagrant/06-29/15:34:20/~ ldd /bin/cat
        linux-vdso.so.1 (0x00007ffdb0ffd000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fe25ef2c000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fe25f526000)

vagrant@vagrant/06-29/15:31:38/~ objdump -T /lib/x86_64-linux-gnu/libc.so.6 | grep -F ".text" | grep fileno
00000000000877b0  w   DF .text  000000000000002c  GLIBC_2.2.5 fileno_unlocked
00000000000877b0  w   DF .text  000000000000002c  GLIBC_2.2.5 fileno
```

### get executable file dynamic linked libraries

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