# Week 0

## Getting started 

I wanted to start learning Go by doing some hands-on coding. But I needed a project to work on.
First thought was to do something similar to an assignment I had in my Systems Programming class at University: writing a minishell. So I started writing code for 'gosh', a Go Shell.

Quickly after starting, I thought that one of features of go is that binaries are self contained (everything is statically compiled). There are some things that need to be independent, like an init system that doesn't have libc available.

So how really starting from scratch and trying to build an userspace for Linux? 
Enter **GoLinux**.

Writing a hello world program that the Linux kernel executes is easy enough.

    package main
    
    import "fmt"
    
    func main() {
    	fmt.Println("Welcome to GoLinux!")
    
    	for {
    
    	}
    }

Then all you have to do is creating and initramfs containing the resulted binary. Example:
	go build init.go
	mkdir initramf
	rm initramfs.gz
	cp init initramfs/init

	cd initramfs
	find . | cpio -H newc -o > ../initramfs.cpio
	cd ..

	cat initramfs.cpio | gzip > initramfs.gz

Then run a qemu-kvm VM with a kernel and the intiramfs. For example:

	qemu-system-x86_64 -kernel /boot/vmlinuz-linux -initrd initramfs.gz

The system starts, boots the kernel and executes init. Just be careful that init never terminates because if init dies, the kernel panics.

Next I wanted to get some input to the process. And I git a small problem because any keystrockes weren't reaching the process. After some time debugging it turned out that the emulator was the problem. Since it was providing some graphic input, the console wasn't the console. The simple solution was to boot the kernel with just a serial console as such:

        qemu-system-x86_64 -nographic -kernel /boot/vmlinuz-linux -initrd initramfs.gz -append "console=ttyS0"

Just to note, during the previous debug I found out an interesting thing: Go standard lib doesn't have a wrapper for ioctl syscall. But if you really want it, you can do anything with the **syscall.Syscall** function.

After getting stdin, out and err, things were rolling. I started with a 'shell' that can take some commands like 'ls' and 'cat' to view directory and file contents. But I didn't have much content on the rootfs. So I decided to get some content from procfs and sysfs. After that, navigating in the VFS was starting to get interesting.

More interesting was to find how the kernel stops. Thus I found out about the **reboot** system call. Depending on what parameters you can reboot, halt or poweroff (also hibernate and kexec, if you are interested). I implemented the first 3 as internal commands in the pseudo-shell.

After getting these basic commands (cd, ls, cat, reboot, halt, poweroff) and the ability to have /proc and /sys, I decided to make the first commit.

So far it was fun and I wanted to continue. And I want to track the project on sort of a blog. Will use github's wiki for it.

Writing this while watching Star Trek - Enterprise on Netflix, so I shall call this "Captain's log".