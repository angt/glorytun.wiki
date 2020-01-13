Glorytun only depends on [libsodium](https://github.com/jedisct1/libsodium) version >= 1.0.4.
Which can be installed on a wide variety of systems.

Linux is the platform of choice but the code is standard so it should be easily ported on other posix systems.
It was successfully tested on OpenBSD, FreeBSD and MacOS.

You will need `git`, `make`, `gcc` (or `clang`) and `libsodium`:

    $ sudo apt install git make gcc libsodium-dev    # debian based
    $ sudo yum install git make gcc libsodium-devel  # redhat based

To build and install the latest stable version from GitHub:                                                                                                                                                                                           
                                                                                                                                                                                                                                               
    $ git clone https://github.com/angt/glorytun --recursive --branch stable
    $ cd glorytun
    $ make

When `libsodium` is too old or not available on your system,
just call the script `./sodium.sh` before `make`.

Finally, to install the stripped binary, call:

    $ sudo make install

This will install the stripped binary in `/usr/bin` by default.

As usual you can use options `CC`, `INSTALL`, `prefix` and `DESTDIR` to adapt to your use-cases.

On Linux it is really easy to get a working glorytun without being root.
The only required capability is `CAP_NET_ADMIN`:

    $ sudo setcap cap_net_admin=ep /usr/bin/glorytun

