## How to build opendnp3 library and examples on Windows sybsystem for Linux

1. Install Ubuntu 20 LTS from Microsoft Store

2. Enable WSL (Windows Subsystem for Linux)
   ###### a. First, press the Start key on the keyboard to open the Start menu.
   ###### b. Type “Turn Windows Features on or off” and press Enter
   ###### c. Select the “Windows Subsystem for Linux” checkbox in the Windows Features box and Click OK

3. Install Visual Studio Code and WSL EXTENSION

4. Build and install opendnp3 library
   ###### Launch Ubuntu
   ###### $ sudo apt install build-essential cmake gcc g++ libssl-dev libisl-dev
   ###### $ git clone https://github.com/dnp3/opendnp3.git
   ###### $ cd opendnp3
   ###### $ mkdir build; cd build
   ###### $ cmake .. <options>
   ###### $ make -j
   ###### $ sudi cp ./cpp/lib/libopendnp3.so /usr/lib/
   ###### $ sudo make install (optional)
 
5. Build opendnp3 examples
   ###### Launch Ubuntu
   ###### $ cd opendnp3/cpp/examples/outstation
   ###### $ mkdir build; cd build
   ###### $ cmake ..
   ###### $ make -j

There are two methods to edit WSL files on 10.207.15.94
1. Use VSCode and connect WSL with WSL extension
2. Launch Windows File Explorer and connect to
\\wsl$\Ubuntu-20.04\home\vertiv (vertiv/vertiv)