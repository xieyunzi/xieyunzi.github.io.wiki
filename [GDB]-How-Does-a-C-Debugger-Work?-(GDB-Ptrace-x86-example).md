# How Does a C Debugger Work? (GDB Ptrace/x86 example)

<div class="post-cnt article-cnt">
			<p>When you use GDB, you can see that it has a complete control over your
application process. Hit <kbd>Ctrl</kbd>-<kbd>C</kbd> while the
application is running and the process execution stops, and GDB shows
its current location, stack trace, etc.</p>

<p>But how can it do it?</p>

<h2>How they don't work?</h2>

<p>Let's start first with how it <em>doesn't work</em>. It doesn't simulate the
execution, by reading and interpreting the binary instructions. It
could, and that would work (that the way <var>valgrind</var> memory debugger
works), but that would be too slow. Valgrind slows the application
1000x down, GDB doesn't. That's also the way virtual machines like
<var>Qemu</var> work.</p>

<p>So, what's the trick? Black magic! ... no, that would be too easy.</p>

<p>Another guess? ... ? Hacking! yes, there's a good deal of that, plus
help from the OS kernel.</p>

<p>First of all, there's one thing to know about Linux processes:
<em>parent</em> processes can get additional information about their
children, in particular the ability to <var>ptrace</var> them. And, you can
guess, the debugger is the parent of the debuggee process (or it
becomes, processes can adopt a child in Linux :-).</p>

<h2>Linux Ptrace API</h2>

<p>Linux <a href="http://man7.org/linux/man-pages/man2/ptrace.2.html">ptrace</a> API
allows a (debugger) process to access low-level information about
another process (the debuggee). In particular, the debugger can:</p>

<ul>
<li>read and write the debuggee's memory: <var>PTRACE_PEEKTEXT</var>,
<var>PTRACE_PEEKUSER</var>, <var>PTRACE_POKE...</var></li>
<li>read and write the debuggee's CPU registers: <var>PTRACE_GETREGSET</var>,
<var>PTRACE_SETREGS</var>,</li>
<li>be notified of system events: <var>PTRACE_O_TRACEEXEC</var>,
<var>PTRACE_O_TRACECLONE</var>, <var>PTRACE_O_EXITKILL</var>, <var>PTRACE_SYSCALL</var> (you
can recognize the <var>exec</var> syscall, <var>clone</var>, <var>exit</var>, and all the other
syscalls)</li>
<li>control its execution: <var>PTRACE_SINGLESTEP</var>, <var>PTRACE_KILL</var>,
<var>PTRACE_INTERRUPT</var>, <var>PTRACE_CONT</var> (notice the CPU single-stepping
here)</li>
<li>alter its signal handling: <var>PTRACE_GETSIGINFO</var>, <var>PTRACE_SETSIGINFO</var></li>
</ul>

<h3>How is Ptrace implemented?</h3>

<p>Ptrace implementation is outside of the scope of this post, but I
don't want to move the black-box one step above, so let me explain
quickly how it works (I'm no kernel expert, please correct me if I'm
wrong and excuse me if I simplify too much :-).</p>

<p>Ptrace
<a href="https://github.com/torvalds/linux/blob/master/kernel/ptrace.c">is part of Linux kernel</a>,
so it has access to <strong>all</strong> the kernel-level information about the
process:</p>

<ul>
<li><a href="https://github.com/torvalds/linux/blob/98959948a7ba33cf8c708626e0d2a1456397e1c6/kernel/ptrace.c#l520">reading</a>
and writing data? Linux's
<a href="http://www.fsl.cs.sunysb.edu/kernel-api/re256.html"><var>copy_to/from_user</var></a></li>
<li><a href="https://github.com/torvalds/linux/blob/98959948a7ba33cf8c708626e0d2a1456397e1c6/kernel/ptrace.c#L767">accessing</a>
CPU registers? easy with
<a href="https://github.com/torvalds/linux/blob/98959948a7ba33cf8c708626e0d2a1456397e1c6/include/linux/regset.h#L331"><var>copy_regset_to/from_user</var></a>. (There
is nothing complicated here, as CPU registers are saved somewhere in
Linux's
<a href="https://github.com/torvalds/linux/blob/9a3c4145af32125c5ee39c0272662b47307a8323/include/linux/sched.h#L1224"><var>struct task_struct *</var></a>
scheduler structures, when the process is unscheduled.</li>
<li><a href="https://github.com/torvalds/linux/blob/98959948a7ba33cf8c708626e0d2a1456397e1c6/kernel/ptrace.c#L602">changing</a>
the signal handling? update field
<a href="https://github.com/torvalds/linux/blob/9a3c4145af32125c5ee39c0272662b47307a8323/include/linux/sched.h#L1494"><var>last_siginfo</var></a></li>
<li><a href="https://github.com/torvalds/linux/blob/98959948a7ba33cf8c708626e0d2a1456397e1c6/kernel/ptrace.c#L739">single-stepping</a>?
set the right flag
(<a href="http://lxr.free-electrons.com/source/arch/arm/kernel/hw_breakpoint.c#L671">ARM</a>,
<a href="http://lxr.free-electrons.com/source/arch/x86/kernel/step.c#L104">x86</a>)
on the task structure and, before triggering the execution, on the
processor.</li>
<li>Ptrace is also <em>hooked</em> (search for function
<a href="https://github.com/torvalds/linux/search?utf8=%E2%9C%93&amp;q=ptrace_event"><var>ptrace_event</var></a>)
in many scheduling operations, so that it can send a
<a href="https://github.com/torvalds/linux/blob/9a3c4145af32125c5ee39c0272662b47307a8323/include/linux/ptrace.h#L120"><var>SIGTRAP</var> signal</a>
to the debugger if requested (<var>PTRACE_O_TRACEEXEC</var> option and its
family).</li>
</ul>

<h3>What about systems without Ptrace?</h3>

<p>The explanation above targeted Linux native debugging, but it's valid
for most of the other environments. To get a clue on what GDB asks to
its different targets, you can take a look at the operations of its
<a href="https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=blob;f=gdb/target.h;h=d363b61bc32bb856b85bc9d49cc97ca2577d7c5a;hb=HEAD#l395">target stack</a>. </p>

<p>In this target interface, you can see all of the high-level operations
required for C debugging:</p>

<pre>struct target_ops 
{
  struct target_ops *beneath;   /* To the target under this one.  */
  const char *to_shortname; /* Name this target type */
  const char *to_longname;  /* Name for printing */
  const char *to_doc;       /* Documentation.  Does not include trailing
               newline, and starts with a one-line descrip-
               tion (probably similar to to_longname).  */

 void (*to_attach) (struct target_ops *ops, const char *, int);
 void (*to_fetch_registers) (struct target_ops *, struct regcache *, int);
 void (*to_store_registers) (struct target_ops *, struct regcache *, int);
 int (*to_insert_breakpoint) (struct target_ops *, struct gdbarch *,
             struct bp_target_info *);
 int (*to_insert_watchpoint) (struct target_ops *,
             CORE_ADDR, int, int, struct expression *);
 ...
}
</pre>

<p>The generic part of GDB calls these functions, and the target-specific
parts implement them. It is (conceptually) shaped as a stack, or a
pyramid: the top of the stack is quite generic, for instance: </p>

<ul>
<li>OS specific
(<a href="https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=blob;f=gdb/linux-fork.c;h=d7eaeb1d86999498b613f099b1b4cd50882184af;hb=HEAD">Linux</a>)</li>
<li>Local or
<a href="https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=blob;f=gdb/remote.c;h=4b9b0991c65ffeeb6a817824266d450a76bc406a;hb=HEAD">remote</a> debugging</li>
<li>Debug-method specific
(<a href="https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=blob;f=gdb/inf-ptrace.c;h=6eb8080242349296e43dcc19df4a0896e6093fa8;hb=HEAD">ptrace</a>,
<a href="https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=blob;f=gdb/inf-ttrace.c;h=dceea421b3a47f8206dffab73bf3d9a8c4cc54a3;hb=HEAD">ttrace</a>)</li>
<li>Instruction-set specific (Linux
<a href="https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=blob;f=gdb/arm-linux-nat.c;h=b9b99966bb45d41bace5a3524e34ecc612851cda;hb=HEAD">ARM</a>,
Linux
<a href="https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=blob;f=gdb/x86-linux-nat.c;h=b2141ebcd335b2fffde7041ee3501031dff61daa;hb=HEAD">x86</a>)</li>
</ul>

<p>The
<a href="https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=blob;f=gdb/remote.c;h=4b9b0991c65ffeeb6a817824266d450a76bc406a;hb=HEAD">remote</a>
target is interesting, as it splits the execution stack between two
"computers", through a communication protocol (TCP/IP, serial port).</p>

<p>The remote part can be <var>gdbserver</var>, running in another Linux box. But
it can also be an interface to a hardware-debugging port (JTAG) or a
virtual machine hypervisor (e.g
<a href="http://en.wikipedia.org/wiki/QEMU">Qemu</a>), that will play the role of
the kernel+ptrace. Instead of querying the OS kernel structures, the
remote debugger stub will query the hypervisor structures, or directly
the hardware registers of the processor. </p>

<p>For further reading about this remote protocol, Embecosm wrote a
<a href="http://www.embecosm.com/appnotes/ean4/embecosm-howto-rsp-server-ean4-issue-2.html">detail guide about the different messages</a>. <a href="https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git;a=blob;f=gdb/gdbserver/server.c;h=173a22ea06ddfe696f1360376ba2c28e23d10b22;hb=HEAD#l469">Gdbserver event-processing loop</a>
is there, and
<a href="https://github.com/qemu/qemu/blob/master/gdbstub.c">Qemu gdb-server stub</a>
is also online.</p>

<h3>To sum up</h3>

<p>We can see here that all the low-level mechanisms required to
implement a debugger are there, provided by this <var>ptrace</var> API:</p>

<ul>
<li>Catch the <var>exec</var> syscall and block the start of the execution,</li>
<li>Query the CPU registers to get the process's current instruction and
stack location,</li>
<li>Catch for <var>clone/fork</var> events to detect new threads,</li>
<li>Peek and poke data addresses to read and alter memory variables.</li>
</ul>

<p>But is that all a debugger does? no, that just the very low level
parts ... It also deals with symbol handling. That's link between the
binary code and the program sources. And one thing is still missing,
maybe the most important one: breakpoints! I'll first explain how
breakpoints work as it's quite interesting and tricky, then I'll come
back on symbol management.</p>

<h2>Breakpoints are not part of Ptrace API</h2>

<p>As we've seen above, breakpoints are not part of <var>ptrace</var> API
services. But we can alter the memory, and receive the debugee's
signals. You can't see the link? That's because breakpoint
implementation is quite tricky and hacky! Let's examine how to set a
breakpoint at a given address:</p>

<ol>
<li>The debugger reads (ptrace peek) the binary instruction stored at
this address, and saves it in its data structures.</li>
<li>It writes an <em>invalid</em> instruction at this location. What ever this
instruction, it just has to be invalid.</li>
<li>When the debuggee reaches this invalid instruction (or, put more
correctly, the processor, setup with the debuggee memory context), the
it won't be able to execute it (because it's invalid).</li>
<li>In modern multitask OSes, an invalid instruction doesn't crash the
whole system, but it gives the control back to the OS kernel, by
raising an <em>interruption</em> (or a fault).</li>
<li>This interruption is translated by Linux into a <var>SIGTRAP</var> signal,
and transmitted to the process ... or to it's parent, as the debugger
asked for.</li>
<li>The debugger gets the information about the signal, and checks the
value of the debuggee's instruction pointer (i.e., <em>where</em> the trap
occurred). If the <var>IP</var> address is in its breakpoint list, that means
it's a debugger breakpoint (otherwise, it's a fault in the process,
just pass the signal and let it crash).</li>
<li>Now that the debuggee is stopped at the breakpoint, the debugger
can let its user do what ever s/he wants, until it's time to continue
the execution.</li>
<li>To continue, the debugger needs to 1/ write the correct instruction
back in the debuggee's memory, 2/ single-step it (continue the
execution for one CPU instruction, with ptrace single-step) and 3/
write the invalid instruction back (so that the execution can stop
again next time). And 4/, let the execution flow normally.</li>
</ol>

<p>Neat, isn't it? As a side remark, you can notice that this algorithm
will not work if not <em>all</em> the threads are stopped at the same time
(because running threads may pass the breakpoint when the <em>valid</em>
instruction is in place). I won't detail the way GDB guys solved it,
but it's discussed in detail this paper:
<a href="https://communities.mentor.com/docs/DOC-3037">Non-stop Multi-threaded Debugging in GDB</a>. Put
briefly, they write the instruction somewhere else in memory, set the
instruction pointer to that location and single-step the
processor. But the problem is that some instruction are
<em>address</em>-related, for example the jumps and conditional jumps ...</p>

<h2>Symbol and debug information handling</h2>

<p>Now, let's come back to the symbol and debug information handling
aspect. I didn't study that part into details, so I'll only present an
overview.</p>

<p>First of all, can we debug <em>without</em> debug information and symbol
addresses? The answer is yes, as, as we've seen above, all the
low-level commands deal with CPU registers and memory addresses, and
not source-level information. Hence, the link with the sources are
only for the user's convenience. Without debug information, you'll see
your application the way the processor (and the kernel) see it: as
binary (assembly) instructions and memory bits. GDB doesn't need any
further information to translate binary data into CPU instructions:</p>

<pre>(gdb) x/10x $pc # heXadecimal representation
0x402c60:   0x56415741  0x54415541  0x55f48949  0x4853fd89
0x402c70:   0x03a8ec81  0x8b480000  0x8b48643e  0x00282504
0x402c80:   0x89480000  0x03982484
(gdb) x/10i $pc # Instruction representation
=&gt; 0x402c60:    push   %r15
0x402c62:   push   %r14
0x402c64:   push   %r13
0x402c66:   push   %r12
0x402c68:   mov    %rsi,%r12
0x402c6b:   push   %rbp
0x402c6c:   mov    %edi,%ebp
0x402c6e:   push   %rbx
0x402c6f:   sub    $0x3a8,%rsp
0x402c76:   mov    (%rsi),%rdi
</pre>

<p>Now if we add symbol handling information, GDB can match addresses
with symbol names:</p>

<pre>(gdb) $pc
$1 = (void (*)()) 0x402c60 &lt;main&gt;
</pre>

<p>You can list the symbols of an ELF binary with <var>nm -a $file</var>:</p>

<pre>nm -a /usr/lib/debug/usr/bin/ls.debug | grep " main"
0000000000402c60 T main
</pre>

<p>GDB will also be able to display the stack trace (more on that later),
but with a limited interest:</p>

<pre>(gdb) where
#0  write ()
#1  0x0000003d492769e3 in _IO_new_file_write ()
#2  0x0000003d49277e4c in new_do_write ()
#3  _IO_new_do_write ()
#4  0x0000003d49278223 in _IO_new_file_overflow ()
#5  0x00000000004085bb in print_current_files ()
#6  0x000000000040431b in main ()
</pre>

<p>We've got the PC addresses, the corresponding function, but that's
it. Inside a function, you'll need to debug in assembly!</p>

<p>Now let's add debug information: that's the DWARF standard, <var>gcc -g</var>
option. I'm not very familiar with this standard, but I know it
provides:</p>

<ul>
<li>address to line and line to address mapping</li>
<li>data type definitions, including typedefs and structures</li>
<li>local variables and function parameters, with their type</li>
</ul>

<p>Try <var>dwarfdump</var> to see the information embedded in you
binaries. <var>addr2line</var> also uses these information:</p>

<pre>$ dwarfdump /usr/lib/debug/usr/bin/ls.debug | grep 402ce4
0x00402ce4  [1289, 0] NS
$ addr2line -e /usr/lib/debug/usr/bin/ls.debug  0x00402ce4
/usr/src/debug/coreutils-8.21/src/ls.c:1289
</pre>

<p>Many source-level debugging commands will rely on these information,
like the command <var>next</var>, that sets a breakpoint at the address of the
next line, the <var>print</var> command that relies on the types to display the
variables in the right type (<var>char</var>, <var>int</var>, <var>float</var>, instead of
binary/hexadecimal!).</p>

<h2>Last words</h2>

<p>We've seen many aspects of debugger's internals, so I'll just say a
few words of the last points:</p>

<ul>
<li>the stack trace is "unwinded" from the current frame (<var>$sp</var> and
<var>$bp</var>/#<var>fp</var>) upwards, one frame at a time. Functions' name,
parameters and local variables are found in the debug information.</li>
<li><var>watchpoints</var> are implemented (if available) with the help of the
processor: write in its registers which addresses should be
monitored, and it will raise an exception when the memory is read or
written. If this support is not available, or if you request more
watchpoints than the processor supports ... then the debugger falls
back to "hand-made" watchpoints: execute the application instruction
by instruction, and check if the current operation touches a
watchpointed address. Yes, that's very slow!</li>
<li>Reverse debugging can be done this way too, record the effect of
each instruction, and apply it backward for reverse execution.</li>
<li>Conditional breakpoints are normal breakpoints, except that,
internally, the debugger checks the conditions before giving the
control to the user. If the condition is not matched, the execution
is silently continued.</li>
</ul>

<p>And play with <var>gdb gdb</var>, or better (way better actually), <var>gdb --pid $(pidof gdb)</var>, because two debuggers in the <em>same</em> terminal is insane :-). Another great thing for learning is system debugging:</p>

<pre>qemu-system-i386 -gdb tcp::1234
gdb --pid $(pidof qemu-system-i386)
gdb /boot/vmlinuz --exec "target remote localhost:1234"
</pre>

<p>but I'll keep that for another article!</p>
			<p class="clearboth"></p>
		</div>

https://blog.0x972.info/?d=2014/11/13/10/40/50-how-does-a-debugger-work