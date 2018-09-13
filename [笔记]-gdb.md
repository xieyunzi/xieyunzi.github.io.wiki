## commands

- step
- next
- nexti
- break
  - `b <function name>` 设置断点
  - `b *<address>` 设置内存地址断点, 例: `b *main+4`, `b *0x0000666`
- info
  - `i locals`
  - `i args`
  - `i sharedlibrary`
  - `i symbol getenv`

    ```gdb
    >>> i symbol getenv
    getenv in section .text of /lib/x86_64-linux-gnu/libc.so.6
    >>> p getenv
    $7 = {<text variable, no debug info>} 0x7ffff7a6f090 <__GI_getenv>
    >>> p __GI_getenv
    $8 = {char *(const char *)} 0x7ffff7a6f090 <__GI_getenv>
    ```
  - https://sourceware.org/gdb/onlinedocs/gdb/Symbols.html
- `whatis <variable> or ptype <variable>` 查看变量类型
- call
- print
- set
  - `set variable <variable> <value>` 修改变量
- watch
  - [show can-use-hw-watchpoints](https://stackoverflow.com/questions/58851/can-i-set-a-breakpoint-on-memory-access-in-gdb)
- commands
- list
- help
- save
  - `save br .gdb-br`

## ref

- https://gist.github.com/williballenthin/8bd6e29ad8504b9cb308039f675ee889
- [linux gdb调试器用法全面解析](https://segmentfault.com/a/1190000003733061)
- [GDB 自动化操作的技术](https://segmentfault.com/a/1190000005367875)
- https://unprovable.github.io/jekyll/update/2017/03/11/GDB-Cheatsheet.html
- https://www.recurse.com/blog/7-understanding-c-by-learning-assembly