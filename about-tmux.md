## 相关技术

- tmux
  - tty
    - forkpty, openpty
      - /dev/ptmx
      - /dev/ttys
    - ncurses
  - misc
    - $TERM
    - terminfo(5)
    - infocmp
    - https://github.com/tmux/tmux/wiki/FAQ
- windows manager
  - awesome
  - i3
  - chunkwm (mac os)

## 笔记

tmux 是至少有两个进程(server, client)，事件驱动的，与 tty 有交互的程序，用 gdb 调试不方便。
但本身的日志很充分，可以完整的记录运行流程。

### 日志

日志分为3个文件，使用 `tmux -vv` 开启

- `proc_start` 调用 `log_open` 创建 `tmux-client-xxx.log` 和 `tmux-server-xxx.log`
- `server_start` 的时候调用 `tty_create_log` 创建 `tmux-log-xxx.log`

## 其他

```
tmux set-window-option mode-keys vi
tmux copy-mode \; send -X begin-selection
```