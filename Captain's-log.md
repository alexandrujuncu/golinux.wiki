# Week 0

## Getting started 

(reference commit: 9a67ea8ab96e5a851a3edc221c4c6ce7d566d596) 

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

## Moving forward

(reference commit: a7265263de7a2c5d126eaa0c33b959f9e7c72a4b) 

Next step, implementing the state-of-the-art technology of multiprocessing (well, it was new at some point in the last 30 years). The point is to make init spawn new processes, like a shell for example.

Time to separate init code from gosh, the Go shell. On a normal Linux/Unix system, init process (PID 1) forks login (or perhaps some terminal multiplexers first), which authenticates users and then start a shell. I'll be doing the login part later, for now, just start a new shell process as root.

When dealing with Go, things are slightly different from the start, because even if you have one process (with Go runetime) you end up having several 'lightweight processes' (aka kernel level threads) from the start. So it wasn't a surprise to see in /proc/ several PIDs even if only init was running. It's still PID 1 but there are several kernel threads running part of the same process group. So without intentionally forking something, we are already multiprocessing.

But how does Go fork processes? Not that easy. First off all, we need to understand that Go is not really meant for manual process/thread management. Its goroutines do a combination of user and kernel level threads and take the job of managing threads away from the developer. But when making a shell, we do need to spawn new processes. And usually this is where fork and exec come in.
The syscall package is a good starting place, but first surprise is that there no fork call. There is syscall.Exec which will just replace the process address space completely and there is syscall.ForkExec. But if I wanted to use syscall directly, I should have used C. The point is to take advantage of Go's standard library. So I went with os.exec's set of commands.

So now I have the possibility of starting new processes with new executables. But still there is only one terminal so init forks gosh but gosh will be the only thing in foreground so init's only job is to wait for gosh to finish. Same thing if we start a new process from the shell: gosh with wait for its only running child.

But what external command? I needed one, as a test. So I wrote the most basics of programs, one that prints a character on screen forever. It's a clone of 'yes' and I called it *da*, which is the Romanian word for 'yes' (also Russian, but I am from Romania).

I don't intend to write a lot of small programs in the true Unix and GNU style. Why? Because Go links everything statically in one binary, so each executable file will be huge even if it does nothing more than printing 'Hello World'. So the approach for shell commands in the near future will be internal ones.

Now I can start external commands/processes in the shell. But what happens when you have a process that doesn't ever end? The shell needs to be able to stop and terminate child processes. And that is one more thing on the TODO list.


## Going multiuser

(reference commit: 4b545759a05ac728d3e934214d3524cb418907d4) 

So far everything has been done as root, and we know that most things on a system do NOT run as root. Therefore the next obvious step is to implement a login mechanism. I still don't have pseudo terminal support so only one user can login at a time, but I want to have several users that can login.
Keeping with the idea that I want to have a few executables as possible on the system, the login functionality will be part of init.

On a Linux/Unix system, basic password management is done with the /etc/passwd file, so the task was to basically parse the contents of that file and act based on them. I used the standard format. I expected more of an issue with the forking a new processes (the shell) and also switching the current uid/gid. But go made it easy after reading the answer here: http://grokbase.com/t/gg/golang-nuts/153v50e5nz/go-nuts-trouble-running-exec-command-as-a-different-unix-user

Init now loops through offering a prompt (rather thank just forking a root shell). My first problem as reading from stdin a passord (so without printing the characters). This looks to be a bigger problem than expected (some details here: http://stackoverflow.com/questions/2137357/getpasswd-functionality-in-go) and the solutions involve using some 3rd party code that I don't want to use, or write something myself. Since it's not something that is a stopper, I decided to just have passwords in plain view for now (still doing this to play around with Go, not make something for real life). And since I was doing that, I didn't bother with encrypted passwords in /etc/passwd (or /etc/shadow) either. So two things on the TODO list for the future (password input and encrypted password storage).

But the good part about this step is that I am starting to write Go like Go (and not like C). First, I tried to work more on the coding style (especially after seeing https://talks.golang.org/2014/names.slide). Writing camelCase for me is painful.
Also, i started using goroutines and channels and proved to be interesting. A simple usecase was doing the parsing of /etc/passwd contents and the validation of each entry against a query in two separate threads and using a channel to transport the data. This also helped reusing some code: parsing the file and pushing the data into a channel can be useful for both a function that needs to search for username and one that searches for uid, for example.
And rather than using the C way of returning errors (0 and -ESOMETHING), I started using the error module which are very simple.

Still getting started here.

# Week 1

## Environment variables

(reference commit: 01c7075145ac5f3e24c071a84cdb536e346cd128) 

One of the most important things in a shell (and in the OS, in general) are environment variables. Basically a key-value pair of strings that can be passed from parent to child process. So that was the next thing I wanted to do.
Login is the one that sets the first environment variables, which are based on the /etc/passwd file. Variables like HOME, USER, SHELL, are set by login and inherited by the user's shell.

It wasn't hard to achieve, it just involved passing an extra argument to Cmd while running exec. And it's just string manipulation. Getting and setting in the process it's easy enough with just calling os.Getenv and os.Setenv.

One of the commands that needs environment variables is cd.. sometimes. For example when you run ''cd' without any arguments, it should take you to the home directory. The only way of knowing the path is either parsing the /etc/passwd file or reading the environment variable. Another variable cd user is OLDPWD which is the previous directory. Also worth a mention is PWD which is the current directory. However this is also can be retrieved with os.Getwd().

# Week 1

## Mounting filesystems

Reference commits:
b23ea321128b966d07f40ca5b60ebd44a17cf5e2 gosh: implement mount
5d2eb936b5bb3a529c43f410c5e30200f7a16924 init: Revise kernel related mountpoints
1129582141bb7754a41eee7c1c90b881904419de init: Split into separate files

Haven't had much time this week to push things forward, but I did try to get some filesystem support.
Before doing that, I realized that I was missing some things from the kernel. Most filesystems are implemented as kernel modules (which usually make sense, since there are a lot of them and not all are constantly used, therefore they don't need to be compiled into the kernel image). But since my root file system as of now is stripped to a minimum (kernel is supplied by the bootloader) modules weren't on the list.
So I decided that rather dealing with module files, I compiled a Vanilla kernel (I pinked version 3.14 since I like that version number) with everything needed built in (filesystems, networking etc.). On the plus side, something changed regarding the console and I now have full control in Qemu-KVM so I don't need to redirect to serial line. Now I am running the system like this:
	qemu-system-x86_64 -kernel linux/arch/x86_64/boot/bzImage -initrd initramfs.gz -hda disk -hdb disk2

(disk1 containing a partition table with GPT and disk2 is a disk directly formatted as ext4).

Next step, implement the simple command 'mkdir'.  This could have implied a longer path down umask road, but I'll keep it simple for now. After that, mount command accepting parameters. I had already used the syscall.Mount golibrary call in init, but now it's there so I can mount anything.

Then I git a minor problem: I didn't really have the disk/partition to mount. At first I found it strange because I can see the actual (well..virtual) disks and partitions being detected in the kernel logs, but nothing in /dev. Then again, not that surprising since the basic devfs doesn't do much and usually devices are handled by things like udev. Which would have proved more complicated to implement.
However, after a quick Google search, I found this page: http://unix.stackexchange.com/questions/52713/building-my-own-initrd-how-to-populate-dev-directory which gave me the simple answer: **devtmpfs**. After that, /dev was full of useful files like /dev/null, /dev/random, /dev/zero etc.

And since I was in the neighborhood, I redid the code in init. Now mounting by default procfs, sysfs, devtmpfs.  I separated the code in smaller files and started doing things more Goish.

## Command types

Reference commits:
bb812b24f33fac723e2eacd2ef25a72422cf5f21 gosh: Standardise on command handling

Before moving forward I needed to do another set of clean-up and refactoring.
First I needed to clearly separate the types of commands that I wanted to have. This was something I kept in mind while writing the code before, but to speed things up I just had a switch statement which contained all implemented commands so far, plus a default for external commands.
A shell usually has 3 types of commands:
* internal commands, like cd, pwdm env (implemented) or time (not yet implemented). These are things that make sense within the current shell process and you won't really see them as separate binaries.
* built-in commands. These are hybrids, things that are usually not part of the shell (like mkdir, mount) however that can be also implemented as part of the shell code. Think of how Busybox shell does it: (almost everything is contained in one binary).
* external commands, the ones that call on external binaries for the code and need a fork and an exec to execute. These are the vast majority of commands on a system.

From the start my goal was to concentrate on the built-in commands. Why? First because the way Go is designed, every binary is self contained. Meaning that every executable is a large file (about 2-3 MB). If GoLinux would have all features as separate executables, /bin will occupy most of the space.
But I was also thinking that at some point I will take advantage of Go's ability to handle many things at once. Sill curios if this will make sense.

So now what I did is split clearly the commands available in these categories inside the code. Because the switch that was choosing which command to run was not salable anymore, I started using dictionaries (maps). I have a map for internal commands and one for builtin commands.
These are global variables and I know in Go it's frowned upon but I don't see how else I could do it in a nice way. I separated two files, internal_commands.go and builtin_commands.go as a point where I can link the maps to the functions implementing the functionality of the commands.

I also needed a standard way of function header. So far the runs were voids taking the vector of arguments (array of strings) and returning nothing. It was clear I had to return something. The return code (int) is something Unix systems use in process relationship so at least an integer I would return.
However the return codes aren't always good enough. First, there are not that standard and rarely provide more information except true/false success/fail of a command. Go's error type might come in handy, especially for internal and builtin commands.
Therefore I decided that for now I would return both an int and an error.

One more thing I would like to mention: the name of command functions. As a C/kernel person, I started out with using variable and function names with lowercase and underscore standard. But the Go coding style suggests camelCase so I started using that (and only that).
But I decided to make an exception with the calls to run commands. I will name them "run_something". The reason is simple: commands are case sensitive so running "cd" and "Cd" would be different therefore I can't use runCd and a standard. "run_" + command name (arg[0]) keeping case sensitivity would be the consistent way of doing it.