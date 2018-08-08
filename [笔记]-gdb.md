## commands

- break
  - `b <function name>` 设置断点
  - `b *<address>` 设置内存地址断点, 例: `b *main+4`, `b *0x0000666`
- info
  - `i locals`
  - `i args`
- `whatis <variable> or ptype <variable>` 查看变量类型
- call
- watch
  - [show can-use-hw-watchpoints](https://stackoverflow.com/questions/58851/can-i-set-a-breakpoint-on-memory-access-in-gdb)

## ref

- https://segmentfault.com/a/1190000003733061
- https://segmentfault.com/a/1190000005718889