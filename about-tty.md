## Redirecting Output from a Running Process
https://etbe.coker.com.au/2008/02/27/redirecting-output-from-a-running-process/

February 27, 2008 etbe  10 Comments

Someone asked on a mailing list how to redirect output from a running process. They had a program which had been running for a long period of time without having stdout redirected to a file. They wanted to logout (to move the laptop that was used for the ssh session) but not kill the process (or lose output).

Most responses were of the form “you should have used screen or nohup” which is all very well if you had planned to logout and leave it running (or even planned to have it run for a long time).

Fortunately it is quite possible to redirect output of a running process. I will use cat as a trivial example but the same technique will work for most programs that do simple IO (of course programs that do terminal IO may be more tricky – but you could always redirect from the tty device of a ssh session to the tty device of a screen session).

Firstly I run the command “cat > foo1” in one session and test that data from stdin is copied to the file. Then in another session I redirect the output:

Firstly find the PID of the process:
```
$ ps aux|grep cat
rjc 6760 0.0 0.0 1580 376 pts/5 S+ 15:31 0:00 cat
```

Now check the file handles it has open:
```
$ ls -l /proc/6760/fd
total 3
lrwx—— 1 rjc rjc 64 Feb 27 15:32 0 -> /dev/pts/5
l-wx—— 1 rjc rjc 64 Feb 27 15:32 1 -> /tmp/foo1
lrwx—— 1 rjc rjc 64 Feb 27 15:32 2 -> /dev/pts/5
```

Now run GDB:
```
$ gdb -p 6760 /bin/cat
GNU gdb 6.4.90-debian
Copyright (C) 2006 Free Software Foundation, Inc
[lots more license stuff snipped]
Attaching to program: /bin/cat, process 6760
[snip other stuff that’s not interesting now]
(gdb) p close(1)
$1 = 0
(gdb) p creat(“/tmp/foo3”, 0600)
$2 = 1
(gdb) q
The program is running. Quit anyway (and detach it)? (y or n) y
Detaching from program: /bin/cat, process 6760
```

The “p” command in GDB will print the value of an expression, an expression can be a function to call, it can be a system call… So I execute a close() system call and pass file handle 1, then I execute a creat() system call to open a new file. The result of the creat() was 1 which means that it replaced the previous file handle. If I wanted to use the same file for stdout and stderr or if I wanted to replace a file handle with some other number then I would need to call the dup2() system call to achieve that result.

For this example I chose to use creat() instead of open() because there are fewer parameter. The C macros for the flags are not usable from GDB (it doesn’t use C headers) so I would have to read header files to discover this – it’s not that hard to do so but would take more time. Note that 0600 is the octal permission for the owner having read/write access and the group and others having no access. It would also work to use 0 for that parameter and run chmod on the file later on.

After that I verify the result:
```
ls -l /proc/6760/fd/
total 3
lrwx—— 1 rjc rjc 64 2008-02-27 15:32 0 -> /dev/pts/5
l-wx—— 1 rjc rjc 64 2008-02-27 15:32 1 -> /tmp/foo3 <====
lrwx—— 1 rjc rjc 64 2008-02-27 15:32 2 -> /dev/pts/5
```

Typing more data in to cat results in the file /tmp/foo3 being appended to.

Update: If you want to close the original session you need to close all file handles for it, open a new device that can be the controlling tty, and then call setsid().


***

## [what-is-stored-in-dev-pts-files-and-can-we-open-them](https://unix.stackexchange.com/questions/93531/what-is-stored-in-dev-pts-files-and-can-we-open-them/93640)

Nothing is stored in `/dev/pts`. This filesystem lives purely in memory.

Entries in `/dev/pts` are [pseudo-terminals](https://en.wikipedia.org/wiki/Pseudo_terminal) (pty for short). Unix kernels have a generic notion of [terminals](http://pubs.opengroup.org/onlinepubs/009695399/basedefs/xbd_chap11.html#tag_11). A terminal provides a way for applications to display output and to receive input through a [terminal device](http://pubs.opengroup.org/onlinepubs/009695399/basedefs/xbd_chap03.html#tag_03_390). A process may have a *[controlling terminal](http://pubs.opengroup.org/onlinepubs/009695399/basedefs/xbd_chap03.html#tag_03_114)* — for a text mode application, this is how it interacts with the user.

Terminals can be either hardware terminals (“tty”, short for “teletype”) or pseudo-terminals (“pty”). Hardware terminals are connected over some interface such as a serial port (`ttyS0`, …) or USB (`ttyUSB0`, …) or over a PC screen and keyboard (`tty1`, …). Pseudo-terminals are provided by a terminal emulator, which is an application. Some types of pseudo-terminals are:

 * GUI applications such as xterm, gnome-terminal, konsole, … transform keyboard and mouse events into text input and display output graphically in some font.
 * Multiplexer applications such as screen and tmux relay input and output from and to another terminal, to decouple text mode applications from the actual terminal.
 * Remote shell applications such as sshd, telnetd, rlogind, … relay input and output between a remote terminal on the client and a pty on the server.

If a program opens a terminal for writing, the output from that program appears on the terminal. It is common to have several programs outputting to a terminal at the same time, though this can be confusing at times as there is no way to tell which part of the output came from which program. Background processes that try to write to their controlling terminal may be [automatically suspended by a SIGTTOU signal](http://pubs.opengroup.org/onlinepubs/009695399/basedefs/xbd_chap11.html#tag_11_01_04).

If a program opens a terminal for reading, the input from the user is passed to that program. If multiple programs are reading from the same terminal, each character is routed independently to one of the programs; this is not recommended. Normally there is only a single program actively reading from the terminal at a given time; programs that try to read from their controlling terminal while they are not in the [foreground](http://pubs.opengroup.org/onlinepubs/009695399/basedefs/xbd_chap03.html#tag_03_183) are [automatically suspended by a SIGTTIN signal](http://pubs.opengroup.org/onlinepubs/009695399/basedefs/xbd_chap11.html#tag_11_01_04).

To experiment, run `tty` in a terminal to see what the terminal device is. Let's say it's `/dev/pts/42`. In a shell in another terminal, run `echo hello >/dev/pts/42`: the string `hello` will be displayed on the other terminal. Now run `cat /dev/pts/42` and type in the other terminal. To kill that `cat` command (which will make the other terminal hard to use), press <kbd>Ctrl</kbd>+<kbd>C</kbd>.

Writing to another terminal is occasionally useful to display a notification; for example the [`write`](http://www.freebsd.org/cgi/man.cgi?query=write&sektion=1) command does that. Reading from another terminal is not normally done.

***

## others

- https://www.isi.edu/~yuri/dupx/
- https://github.com/xbalabala/ttylogger
- https://github.com/jerome-pouiller/reredirect/
- https://github.com/xbalabala/ttyrpld
- linux: `man 4 ptmx`, `man 4 pts` - ptmx, pts - pseudoterminal master and slave
- linux: `man stty` - change and print terminal line settings