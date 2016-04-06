This shows how to setup the Contiki toolchain in Arch Linux

1. Install the following packages from AUR:
    ```
    yaourt -S mspgcc-binutils-bin mspgcc-gcc-bin mspgcc-libc-bin mspgcc-mcu-bin
    ```
    This will allow you to cross-compile for MSP430- and AVR-platforms.

2. Clone the Contiki sources from Github:
    ```
    git clone --recursive git://github.com/contiki-os/contiki.git contiki
    ```
    And you should be good to go.

3. You can test your setup by compiling and running the hello-world-example as follows:
    ```
    cd contiki/examples/hello-world
    make TARGET=native hello-world
    ./hello-world.native
    ```
    The last command should result in an output like this:
    ```
    Contiki-2.6-584-g807293a started
    Rime started with address 2.1
    MAC nullmac RDC nullrdc NETWORK Rime
    Hello, world
    ```