# neutra os

neutra is a small 64-bit operating system project for x86. it boots with grub using the multiboot2 protocol and is built as a freestanding kernel.

## requirements

on ubuntu or wsl, install the build tools and emulator:

```bash
sudo apt update
sudo apt install build-essential make nasm binutils gcc-i686-linux-gnu grub-pc-bin grub-common xorriso mtools qemu-system-x86
```

in particular, the makefile expects:

- `i686-linux-gnu-gcc` for compiling 32-bit freestanding c code
- `i686-linux-gnu-ld` for linking the kernel
- `nasm` for assembling x86 boot and sound code
- `gcc` for building the host-side fat12 image tool
- `grub-mkrescue` and `xorriso` for creating the bootable iso
- `qemu-system-i386` to run the iso in an emulator

## build

run these commands from the project root, the folder containing `Makefile`:

```bash
make
```

this compiles the boot code and kernel objects, then links them into `kernel.elf`.

create the bootable iso and fat disk image with:

```bash
make iso
```

this creates `os.iso` and `disk.img`. the iso contains the kernel, grub configuration, and kernel memory modules

## run

start the os in qemu:

```bash
make run-iso
```

on windows through wsl, `make run-win` uses the qemu executable configured in the makefile at `/mnt/c/Program Files/qemu/qemu-system-i386.exe` change `QEMU_WIN` in `Makefile` if qemu is installed elsewhere

## clean build files

```bash
make clean
```

removes compiled objects, `kernel.elf`, `os.iso`, and the temporary fat image builder to also remove `disk.img`, run:

```bash
make distclean
```

## updates

### version 0.4

- added core kernel components, including the shell, interrupts, scheduling, disk and fat support
- added the initial kernel memory module structure

### version 0.8

- expanded the archived system with a disk image and additional project content
- continued development of the kernel shell and system components
- added vga graphics

### version 0.9

- added a graphical desktop with a menu and taskbar
- added built-in programs including a browser, editor, explorer, cde, and developer tool
- added javascript, dom, css, cookie, and png image code
- added pci and rtl8139 networking, tcp, dns, http, tls, and mbedtls sources
- added sound and usb modules
- added grub iso creation with a fat12 disk image and kernel memory modules
- added dce programming language
- added dce to cde compiler
- added developer
- added brush
- uhh brush
## Dev log


### 18:33 17.11.2026

I decidete to ad a dev log so i dont need to commit every thing that i make 
but talk about that

### 12:35 18.11.2026

I finaly fixed booting evrey time i boot it will crash to recovery mode but now it boots and i will
add better grapics, new window frame, better font, partially working browser, more apps, a secret feature ( good luck finding that iin the code ), a boot screen like linux that soon test scripts and does a self check, and more 

### 21:38 22.11.2026
Okay so i added bootflags.c .h and extendet header.asm and main.asm and will be working on a cross compiler and a elf loader so i can compile and run .exe´s in neutra ig 

### 15:25 24.11.2026
I am now working on the elf loader

### 21:51 07.12.2026

Lets gooooooo i did it, there is now Terminus font now it looks better than before WITHOUT THESE CAPITAL LETTERS and i have removed the start button cuz i dont wanna look like windows AND i did
good progress on the elf loader AND i moved all files to root ( in the os ) becaus i thought would look much cooler to look at

### 22:25 11.12.2026

I am stuck at this stupid "[WARNING] Account check failed; sign in again" and "[WARNING] user sign-in" and this watchdog is absolute dog shit its not intercepting and i dont know why the font at the recovery shell looks bad
and i dont wanna see what will come when i also compile the extra acpi, atapi satapi sata iso9660 exfat vfs ac97 and usb support cuz i was working on dll´s and .elfs and trying to port doom to neutra ( dont ask why ) 
### 00:00 19.12.2026
I dont like that at all, i updated the ui so there are some roundet edges on the windows and i made some icons and redesigned almost everything and now it just bugs
i guess i had still 3 diffrent versions of the desktop ui that is overwriting the pixels but doesnt work cuz i tried to do a window system like in windows for example:
you have 2 windows and on one window is a button and on the other on is another button if i click on the window  in front of window 2, window 1 would be focused and window 2 would no longer take any inputs from the user
if you click on window, window 2 overwrites the pixels that are in the way of window 1 and disables all user inputs
![neutra1.0alpha](Pic/alpha_bugver1.png)
### 23:04 19.12.2026
Hmmm i could add that flight game from TOS, i know how to code basic game engines
i think thats not even bad i could test the performance of neutra through that
but i dont know how to build it so the resolution doesnt matter, it stays the same quality
|| nvm i just closed the game opend terminal and after 2 sec neutra jumpscared me NOT with a System error ( blue screen ) 
but with a kernel panic, this code leaks more memory than a container full of water being bombarded by a nuclear warhead
### unknown 21.12.2026
Uhh neutra? I dont speak enchanting table...

![neutra1.0enchanting table](Pic/enchanting_table_bugver1.png)



### Merry Christmas 19:01  24.12.2026
I builded NTRKRNL.ELF that contains the neutra kernel 
go to the other repo for more information and how this works
## screenshots

### Neutra OS 0.4
![neutra0.4](Pic/Example_shell_oldver0.4.png)

### Neutra OS 0.8
![neutra0.8](Pic/Example_shellver0.8.png)

### Neutra OS 0.9
![neutra0.9](Pic/Example_desktopver0.9.png)

### Neutra OS 0.9 Multi-Tasking
![neutra0.9multitask](Pic/Example_multitaskingver0.9.png)
