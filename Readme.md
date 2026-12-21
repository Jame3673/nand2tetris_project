Note: 
- This project is based on [The Nand2Tetris course](https://www.nand2tetris.org/).
- Everyone are freely to use [the code](https://github.com/Jame3673/nand2tetris_project) of project, modify or fork it.
- The project built on windows environment using Verilog and C, so we lot sure are there any problem when run on other OS.

Project Files
-------------

```text
[project]
    |-----[assembler] : writing and testing assembler
    |
    |-----[data] : sample assembly code for testing 
    |
    |-----[run] : .vvp file for running the computer
    |
    |-----[wave] : containg .vcd files
    |
    |
The other files : code and testbench files for logic gates
```

Install
-------

Most of the project written in **Verilog**, a hardware Description Language, so you need a verilog compiler.
I prefer **Icarus Verilog** because it free and easy to use.

On Windows, the easiest way is install through [MSYS2](https://www.msys2.org/).
Open Msys2 *ucrt64* (the yellow one).

```bash
# update
pacman -Syu

# install icarus verilog
pacman -S mingw-w64-ucrt-x86_64-iverilog

# GTKwave for displaying wave (optional)
pacman -S mingw-w64-ucrt-x86_64-gtkwave
```

How to use
----------

```powershell
# compile
iverilog -Wall -o <output.vvp> <input_tb.v>

# run
iverilog <output.vvp>

# Ex:
# compile the computer
iverilog -Wall -o run/computer.vvp computer_tb.v
# run computer.vvp
iverilog run/computer.vvp
```

Makefile
--------

You can use **make** instead with:
- compile the **computer.v**<br>
`make run` 

- compile only<br>
`make <output>.vvp` 

Testing
-------

To test the computer change the file name in `$readmemb("./data/<input>.dat", rom);`<br>
Then compile and run the **run/computer.vvp**.<br>

You can check the result in **data/sim_log.txt**

Ex:
```text
Time=0 | rst=1 | pc=x | writeM=x | addrM=x | outM=xxxxxxxxxxxxxxxx
Time=3000 | rst=1 | pc=0 | writeM=0 | addrM=x | outM=xxxxxxxxxxxxxxxx
Time=8000 | rst=1 | pc=0 | writeM=0 | addrM=9 | outM=000000000000x00x
Time=10000 | rst=0 | pc=0 | writeM=0 | addrM=9 | outM=000000000000x00x
Time=13000 | rst=0 | pc=1 | writeM=0 | addrM=9 | outM=0000000000001001
Time=18000 | rst=0 | pc=2 | writeM=0 | addrM=9 | outM=0000000000001001
Time=23000 | rst=0 | pc=3 | writeM=0 | addrM=1 | outM=0000000000001010
Time=28000 | rst=0 | pc=4 | writeM=0 | addrM=1 | outM=0000000000000000
Time=33000 | rst=0 | pc=5 | writeM=1 | addrM=16384 | outM=0000000000001010
Time=38000 | rst=0 | pc=6 | writeM=x | addrM=16384 | outM=xxxxxxxxxxxxxxxx
```

Memory address 16384 *(addrM)* is the screen memory and near it *outM* is the result.

Assembler
---------

The assembler for this project is basically a program that manipulate the string and transform to nimary code.

for using it:

`assembler.exe <option> <output.dat> <intput.dat>`

```powershell
./assembler.exe -p add.dat add.txt
```

Note: option -p is stand for **Pass 1** know as the pre-process before convert into binary code.
    What it do is remove all white space and blank line without converting into binary code.  