## [how to derive CPU registers information in each tasks in linux kernel?](https://stackoverflow.com/questions/23928597/how-to-derive-cpu-registers-information-in-each-tasks-in-linux-kernel)

ask_pt_regs(task) provides a pointer to the block of saved registers. They are always located at the top of the task's kernel stack area. The kernel stack area is essentially "empty" while the task is executing. When a system call is executed (or the kernel is entered for other reasons), the "system entry" code is executed (for x86 this is in arch/x86/kernel/entry_{32,64}.S). The pt_regs structure is constructed to match the order of register saves done in the entry code.

https://stackoverflow.com/questions/6746344/how-to-get-saved-registers-of-a-process-in-linux-arm-architecture